I build software end to end, from the interface to the data and infrastructure. For the past year I've done it with AI coding agents (Claude Code, Copilot). That moved my effort from writing code to specifying, reviewing and verifying it. The question I care about most is how a system holds up after launch.

These days, I've been interested in agentic systems. To such systems, I ask the same questions I would pose to any other application: What can it do? What if it breaks? Do I understand why it did that?

## What I’m building

### Agentic systems

- [**Synapse**](https://github.com/iamashraf/synapse): a multi-agent system where each conversation occurs on a path that you can trace in advance and play back later. The agent will request a hand-off or action but the decision is made by another service. There are guardrails and evals and traces.

### Security and identity

- [**service-service-mtls**](https://github.com/iamashraf/service-service-mtls): a demo application showing how one service can identify itself and what actions it’s allowed to perform. A token without its corresponding cert or private key is worthless.

### Voice and telephony

- [**call-insights**](https://github.com/iamashraf/call-insights): call analysis for FreeSWITCH that runs fully local. Whisper transcribes, an analyzer LLM scores the call with quoted evidence, and a judge LLM reviews the score. Audio comes from [mod_audio_tap](https://github.com/iamashraf/mod_audio_tap), a listen-only FreeSWITCH module that streams calls over TLS.
- [**multus-sip-stack**](https://github.com/iamashraf/multus-sip-stack): a SIP voice stack on ordinary Kubernetes. Kamailio dispatches calls to FreeSWITCH, and Multus gives them a real voice-VLAN address, so there is no `hostNetwork` and RTP goes straight to the SBC. Scripts check from a real packet capture that audio flows and no pod IP leaks into SIP or SDP.
- [**experiment-livekit-stunner**](https://github.com/iamashraf/experiment-livekit-stunner): tests the belief that media servers need `hostNetwork` or one public IP per pod. LiveKit runs as an ordinary Kubernetes pod behind the STUNner TURN gateway, and a real two-way call confirms it works.

### Retrieval (RAG)

- [**citesearch**](https://github.com/iamashraf/citesearch): RAG over your own documents. Hybrid keyword and vector search, reranking, and answers with citations from Claude or a local model.

## What I've been learning

I learn through experiments and writing about them, including what didn't work.

- [**GenAI Study Notebook**](https://github.com/iamashraf/genai-study-notebook): 55 short articles explaining how LLMs work, no math needed. Begin by finding out why an LLM tokenizes "strawberry" into three tokens.
- [**Prompting Techniques**](https://github.com/iamashraf/prompting-techniques): 10 techniques on one task. The surprise: with 25 events to choose from, all five techniques that I tested on my little local model chose the most recent 9 events, without mentioning it.
- [**dspy-prompt-lab**](https://github.com/iamashraf/dspy-prompt-lab): 16 short experiments in prompt optimization. Each experiment is evaluated before and after, so that you can see what worked and what was sacrificed.

## Say hello

Are you also trying to figure out how agents would work in practice? Let’s compare ideas. Open an issue on any repository or reach out on [LinkedIn](https://www.linkedin.com/in/heyashraf/).
