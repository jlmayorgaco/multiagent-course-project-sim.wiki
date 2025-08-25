The problem addressed is the decentralized, spatio-temporal coverage and exploration of a bounded domain Q⊂Rd (typically d=2) by a team of n mobile agents to detect an unknown number of stationary targets. The spatial distribution of potential targets is described by an unknown, time-invariant probability density function ϕ:Q→R≥0​.

System Model:

Agents and Dynamics: The system consists of n homogeneous agents, where the state of agent i∈{1,…,n} is its position pi​(t)∈Q. For theoretical tractability, agents are often modeled as single integrators, p˙​i​=ui​, where ui​∈Rd is the control input. The collective state of the swarm is the vector P=[p1T​,…,pnT​]T∈Qn.

Sensing Model: Each agent i possesses a limited sensing capability, characterized by a performance function f(pi​,q) that quantifies the quality of observation of point q∈Q from position pi​. A common model is a disk-based sensor with radius Rs​, where f(pi​,q)=1 if ∥pi​−q∥≤Rs​ and 0 otherwise.

 Communication: Agents operate under decentralized information constraints. Communication is modeled by a time-varying, state-dependent graph G(P)=(V,E(P)), where V={1,…,n} is the set of agents and an edge (i,j)∈E(P) exists if agents i and j can exchange information, typically if ∥pi​−pj​∥≤Rc​ for some communication radius Rc​. Let Ni​(t) denote the set of neighbors of agent i at time t.