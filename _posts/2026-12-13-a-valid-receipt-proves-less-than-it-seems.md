---
layout: post
title: "A valid receipt proves less than it seems"
tags: [confidential-computing, attestation, ai-security]
---
I started looking into this for a very simple reason: I needed to explain in a chat what actually happens when a "confidential AI" service says inference ran inside an enclave. I went and read three different sets of documentation. All of them described the hardware carefully and had diagrams of the cryptography, but none explained what the client does in practice the moment it receives the signed document.

I found that odd, because security documentation tends to be wordy precisely in the most bureaucratic parts. I only wanted to understand one thing: after the sealed environment issues a receipt saying it is running what I asked for, who checks that document, and how? That part was always left implicit, as if the mere existence of a cryptographic signature solved everything.

The thing is, a signature only guarantees where the document came from, not the context in which it is being accepted.

## The receipt proves less than it seems

In the typical commercial flow, you rent a GPU with encrypted memory and the provider guarantees it cannot inspect what runs inside. The hardware generates a signed report full of technical fields; your code reads it, validates it and releases the key that decrypts the model. From then on inference runs, and the provider still has no access to the content.

The problem is that a valid attestation only proves that there is a live confidential machine running firmware signed by the manufacturer. On its own, it does not guarantee that the image running there now is the one you approved, for your tenant, at this exact moment, and not someone else's, or a capture taken ten minutes ago.

"The receipt is valid" is often treated as a synonym for "my model is running there right now, for me". Between those two statements sits a piece of software in the middle: the verifier. It is what turns a technical document into the decision to release a key, and that is where the most interesting problems live.

## Where validation usually fails

In practice, there are four classic ways for a receipt to pass verification even when the environment is not trustworthy:

**Freshness (replay).** If the verifier does not generate its own nonce for each session and does not check that it came back in the document, a receipt captured yesterday still works today. You no longer have proof of the machine's current state, only a record that it existed at some point.

**Workload identity.** If the evidence does not carry the hash of the image you approved, or it does but the verifier's policy never compares that field, you know there is an active enclave but have no idea what code is running inside it.

**Composition (splicing).** This is the scenario that catches my attention the most. The client usually receives two separate pieces of evidence: one from the CPU and one from the GPU. If there is no cryptographic binding tying both reports to the same physical instance, someone who controls the host can combine the CPU of one machine with the GPU of another. Individually, both documents are authentic; the pair is false. Cryptography does not fix a binding error.

**Ignored fields and loose typing.** Debug flags, secure boot state, firmware version and hardware model are in the payload, but are often left out of the validation policy. Worse: in dynamic languages, I have seen checks that evaluate truthiness directly and let the string `"false"` pass as true. On top of that, there are still the traditional mistakes at the token layer: unverified audience (`aud`), `kid` without pinning, algorithm confusion, or a JWKS endpoint controlled by the attacker.

## What I have done so far

Generating new evidence is expensive, because it requires renting a confidential GPU, spinning up a cloud instance and getting the driver version right. Validating evidence that already exists, on the other hand, costs nothing. So that is where I started.

I took a real capture and wrote a policy verifier (`probe.py`) with eleven independent checks, each with its own verdict, and nonce control to catch replay. For each rule, I built a specific negative case in `fixtures.py`: a package altered to violate exactly that requirement and no other:

```bash
python3 fixtures.py
python3 probe.py fixtures/*.json --policy fixtures/policy.json --now 1770000000
```

I kept this isolation rule in the tests because it is the only way to know the verifier detected the problem for the right reason. If the CPU/GPU splicing case triggers three different errors, the bug is probably in my fixture generator, not in the target. I have already lost an entire day debugging a false positive because of this.

It is worth making clear that `probe.py` **does not validate digital signatures**. It only tests the semantics of policies, which is where most implementations slip. Cryptographic verification is a separate, pluggable step.

## What is still open

I still do not know how many production verifiers fall into these problems, because I have not tested a large enough sample. I suspect there are several, but I do not want to commit to numbers without reproducing them.

It is also not clear whether the failures I find will come from implementation mistakes or from gaps in the specification. The difference matters when reporting: one thing is a bug in the code of whoever wrote the verifier; another is the evidence format itself not providing a field to bind CPU and GPU, or the spec simply not saying that it needs to be validated.

Finally, all of this assumes a specific threat model: an adversary who controls the host, the network and the passthrough configuration, but cannot break the cryptography or extract keys from inside the enclave. It makes sense in a multi-tenant public cloud, but may be irrelevant depending on your environment.
