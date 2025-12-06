Welcome to the p2c2r wiki!Overview
P2C2G (Peer‑to‑Cloud‑to‑Gamer) is a distributed computing proof‑of‑concept designed to explore community‑powered cloud gaming. Instead of relying on centralized datacenters, P2C2G simulates multiple peers contributing slices of compute (GPU/CPU). A central Coordinator orchestrates these contributions, handles failover, and assembles results into a playable stream for the Renter (end‑user gamer).
This project demonstrates how idle gamer hardware can be pooled into a mesh cloud, stabilized by a coordinator layer, and delivered as a cloud gaming session.
---
Architecture
• Peers  
Contributor nodes that execute tasks with configurable latency, reliability, and throughput. Each peer reports telemetry (GPU load, CPU load, latency, reliability score) and returns results to the coordinator.
• Coordinator  
Orchestrates task scheduling, failover, and stream assembly. Maintains peer reputation scores, reassigns failed tasks, and ensures ordered output for renter consumption.
• Renter  
The gamer consuming the distributed session. Inputs are relayed to the coordinator, and assembled outputs are streamed back to the renter.
• Data Contracts  
Defined in contracts.py:
	◦ Task: Work unit with payload, deadline, and constraints.
	◦ Result: Output returned by a peer, including status and duration.
	◦ Telemetry: Peer heartbeat data for scheduling decisions.
---
Code Style
• Follow PEP 8 guidelines.
• Use type hints for all function signatures.
• Add docstrings for all classes and public methods.
• Keep functions focused and under 50 lines where possible.
• Maintain modular design in src/p2c2g/:
	◦ peer.py → PeerAgent implementation
	◦ coordinator.py → Coordinator logic
	◦ renter.py → RenterClient implementation
	◦ contracts.py → Data models
---
Development Workflow
1. Make changes in src/p2c2g/ directory.
2. Run tests with pytest tests/.
3. Ensure code passes linting with flake8 and type checking with mypy.
4. Update documentation (docs/) if APIs change.
5. Commit with clear messages referencing modules changed.
---
Current Status
• Proof of Concept demo (examples/poc_demo.py) simulates 5–10 peers contributing compute slices.
• Coordinator supports scheduling, failover, and stream assembly.
• Telemetry and reputation scoring are implemented.
• Next steps: Integrate real workloads (video frames, AI inference), expand peer discovery, and add Dockerized deployment.
---