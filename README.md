# AI Biosecurity and Cloud Infrastructure Analysis: Securing Open-Weight Models

## 1. Executive Summary and Threat Model

Today, there is a big difference between using a closed AI model through a private API and running an open-weight AI model on a rented cloud server. When a user accesses a closed model like GPT or Claude through an API, the company keeps full control. The company stores the model weights on its own servers, logs user activity, and runs strict safety filters on every input and output. However, when a model is open-weight, anyone can download the model files and run them on a cloud GPU instance from providers like AWS, Azure, Google Cloud, RunPod, or Lambda. Once the weights are downloaded, the original developers lose all control over how the model is used.

In this analysis, the main threat actor is an individual or small group with intermediate biology knowledge and access to standard cloud computing. This actor does not need a massive supercomputer or a top-level government lab. With a normal credit card and a rented cloud GPU, they can download a strong open-weight model, remove its built-in safety rules, and use it to help solve difficult biological problems.

My core thesis is simple: safety rules built directly into model weights (like RLHF or DPO) are fragile once the weights are shared publicly, so real biosecurity for open-weight models requires a multi-layer defense combining cloud hardware attestation, inference proxy filtering, and mandatory DNA synthesis screening.

## 2. Biological Bottlenecks and Computational Uplift

During my Bachelor's degree in Biological Sciences at Marien Ngouabi University, I learned that reading a biology textbook is very different from working at a real lab bench. Public scientific literature already contains millions of published papers and reference genomic sequences. However, knowing a genetic sequence is not enough to build a dangerous biological agent. In real wet-lab work, the hardest parts are practical bottlenecks, also called tacit knowledge. For example, a researcher must know how to keep sensitive cells alive, adjust exact growth media conditions, purify fragile proteins without destroying them, stabilize viral vectors, and troubleshoot a protocol step by step when an experiment fails. Usually, learning these skills takes years of hands-on practice.

This is where large language models (LLMs) create a serious risk known as computational uplift. When an LLM is connected to bioinformatics tools, it can act like an experienced lab assistant that helps a non-expert solve wet-lab bottlenecks much faster. In my own early project, [python-automation-and-bio-lab](https://github.com/Christian-ITtech/python-automation-and-bio-lab), I used Python libraries like Biopython and RDKit to automate routine sequence analysis and chemical structure checks. While these tools are great for legitimate research, an unrestricted AI can use the same libraries to automate dangerous tasks.

Specifically, an AI agent connected to code execution tools can:
- **Sequence Analysis**: Analyze long FASTA sequences and identify specific functional regions or mutations.
- **Primer and Cloning Design**: Design custom primers and cloning strategies to assemble genetic material in a lab.
- **Protocol Troubleshooting**: Step through failed lab protocols and suggest exact temperature, pH, or reagent changes to fix errors.
- **Filter Evasion**: Automatically rewrite or encode biological sequences (for example, changing codons while keeping the same amino acid sequence) to bypass simple keyword or regex security filters.

Because the AI can write scripts and test ideas in seconds, it lowers the technical barrier and helps a user move past practical lab obstacles that would normally stop them.

## 3. Vulnerabilities of Self-Hosted Cloud Inference

From my Linux system administration and cloud training at Ensign College, I know that renting a virtual machine gives the user almost total control over the software environment. When someone downloads an open-weight model onto a cloud GPU instance, the safety training added by the original creators can be removed very quickly. There are two common techniques that break model alignment on a rented GPU:

1. **Adversarial Fine-Tuning (LoRA and QLoRA)**: Instead of retraining the entire model, an attacker can use Low-Rank Adaptation (LoRA) or quantized LoRA (QLoRA). By training the model on just a few hundred examples of uncensored question-and-answer pairs, the model learns to stop refusing dangerous requests. Because QLoRA uses very little video memory (VRAM), this process costs only a few dollars and takes a few hours on a single cloud GPU.
2. **Directional Ablation (Abliteration)**: Researchers have found that refusal behavior in many LLMs is controlled by a specific direction inside the model's internal math space (the residual stream). With a technique called abliteration, a user can run a short Python script to find this refusal direction and subtract it directly from the model's weight matrices. This method requires no retraining at all and strips away safety refusals in minutes without hurting the model's biology knowledge.

At the same time, standard cloud infrastructure has major blind spots. On a normal Linux virtual machine, the cloud provider only sees a running hypervisor, encrypted network traffic, and opaque Docker containers. Without special security layers, the cloud host has no visibility into the prompts being sent to the model. Furthermore, once a user modifies the weights using LoRA or abliteration, there is nothing stopping them from uploading those modified weights to another server or sharing them online. Standard cloud firewalls only check network ports; they do not understand AI model weights or biological data.

## 4. Defense-in-Depth Architecture: Cloud and Bio-Screening

To solve these problems, we cannot rely on a single software filter. In my prototype repository, [llm-inference-hardening-linux](https://github.com/Christian-ITtech/llm-inference-hardening-linux), I explored how to lock down a local inference engine. Expanding that approach to cloud environments requires a three-layer defense-in-depth architecture that protects the hardware, the runtime environment, and the physical world.

### Layer 1: Confidential Computing and Hardware Attestation (Cloud and GPU Level)

The first layer secures the physical chip where the model runs. Modern cloud providers like Azure and Google Cloud now offer Confidential Computing using hardware enclaves such as AMD SEV-SNP for CPUs and NVIDIA H100 Confidential Computing for GPUs. These technologies encrypt the data and model weights while they are sitting in memory, so even the host operating system cannot read or steal them. More importantly, hardware attestation allows a cryptographic check before the model starts. The cloud system can verify that the GPU is only running an approved, locked inference container—and not a fine-tuning script or an abliteration tool—before unlocking the model weights.

### Layer 2: Proxy Gateway and Host Hardening (Runtime and Linux Level)

The second layer protects the Linux runtime environment, directly applying the lessons from my [llm-inference-hardening-linux](https://github.com/Christian-ITtech/llm-inference-hardening-linux) project. Instead of exposing the AI engine directly to users, all traffic must pass through a strict reverse proxy gateway (such as a hardened FastAPI service). In this setup:
- **Network Isolation**: The inference container runs on a completely isolated Docker network (`internal: true`) with zero outbound internet access. Even if an attacker finds a bug in the AI model, the container cannot send stolen weights or data to an outside server.
- **Least Privilege Execution**: The container drops all unnecessary Linux kernel capabilities (`cap_drop: ALL`), mounts the model weights as read-only so they cannot be altered on disk, and runs under a minimal unprivileged user ID (`UID 65532`).
- **Scoped Authentication and Pre-Inference Screening**: Users cannot share static passwords. Instead, the proxy checks short-lived HS256 JWT tokens with strict permission scopes. Before any prompt reaches the GPU, the proxy scans the text to block weight-extraction tricks and uses specialized biological classifiers—not just simple regex—to detect hidden FASTA sequences or dangerous protocol requests.

### Layer 3: Downstream DNA Synthesis Screening (Physical Level)

Even the best digital security cannot stop every bad prompt, which is why the third layer focuses on the physical world. An AI model only produces text on a screen; to create a real biological threat, a bad actor must order physical DNA or RNA sequences from a gene synthesis provider. Therefore, the most critical physical checkpoint is mandatory sequence screening. Gene synthesis companies must follow international standards set by groups like the International Gene Synthesis Consortium (IGSC) and the International Biosecurity and Biosafety Initiative for Science (IBBIS). Every ordered sequence must be screened against databases of regulated pathogens and toxins, even if the sequence is short or slightly modified. In addition, providers must enforce strict Know Your Customer (KYC) checks to verify that the buyer belongs to a legitimate, registered laboratory before shipping any genetic material.

## 5. Limitations, Trade-offs, and Conclusion

Building this kind of multi-layer defense comes with real technical and social trade-offs that must be managed carefully. First, there is a clear performance and financial cost. Turning on GPU Confidential Computing adds encryption overhead, which increases inference latency and reduces throughput. Running deep semantic biosecurity checks at the proxy layer also requires extra compute power, making cloud hosting more expensive for smaller organizations.

Second, there is a serious risk of false positives and unequal access to science. If prompt filters or DNA screening rules are too rigid, they will block legitimate researchers working on harmless projects. For example, a scientist studying infectious diseases, clinical diagnostics, or vaccine development in Central Africa might use keywords or sequences that look similar to restricted pathogens. If cloud providers and gene synthesis companies use poorly calibrated filters or overly strict KYC rules, they could accidentally slow down vital public health research in developing regions. Security systems must be tested carefully so they stop real threats without locking out honest scientists.

In conclusion, keeping advanced open-weight AI models safe in biology cannot be solved by model developers alone. Once model weights are public, built-in safety refusals can be removed on any rented GPU. Reducing biological risk requires a shared chain of responsibility: AI developers must design safer architectures and document system limits honestly, cloud providers must use hardware attestation and hardened runtime isolation, and DNA synthesis companies must maintain strict physical screening at the final step. Only by connecting all three layers can we enjoy the benefits of open scientific AI while keeping biosecurity risks under control.
