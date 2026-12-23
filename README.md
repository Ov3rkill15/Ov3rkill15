<img src="./assets/hero.svg" width="100%" alt="Muhamad Alwan Suryadi, full-stack and cyber security. The letters of ALWAN are hashed into a Merkle tree." />

<p align="center">
<a href="https://cv-website-v2-three.vercel.app/"><img src="./assets/link-portfolio.svg" width="32%" alt="Portfolio" /></a>
<a href="https://linkedin.com/in/muhamad-alwan-suryadi-86671433b"><img src="./assets/link-linkedin.svg" width="32%" alt="LinkedIn" /></a>
<a href="mailto:alwansuryadi25@gmail.com"><img src="./assets/link-email.svg" width="32%" alt="Email" /></a>
</p>

I study Information Technology at **Telkom University** in Bandung, where I'm also a lab assistant and tech instructor. I build full-stack and interactive web projects, and I'm learning cyber security and GRC.

My rule is **proof over claims**, so the banner is real. Each letter of ALWAN is hashed with SHA-256, then paired up until one hash is left.

<details>
<summary>Check the hash yourself</summary>

```python
from hashlib import sha256

level = [sha256(c.encode()).digest() for c in "ALWAN"]
while len(level) > 1:
    if len(level) % 2:
        level.append(level[-1])
    level = [sha256(a + b).digest() for a, b in zip(level[::2], level[1::2])]

print(level[0].hex())
# a35d592bdcc149928f422f8f31ba708a84b7c81c9a252a2d5cbe8590262a289d
```

</details>

## Projects

<a href="https://github.com/Ov3rkill15/goalproof-Superteam-Hackathon"><img src="./assets/goalproof.svg" width="100%" alt="GoalProof: World Cup prediction markets on Solana, settled with on-chain proofs. Go, TypeScript, Solana." /></a>

Built for the Superteam World Cup Hackathon. The proof: [a market settled on devnet](https://explorer.solana.com/tx/UqgCj5GxGTAmCxTJ89yD7pfhs7axp8NBdn5L2CcKHqtkCYAkBGgS8SySoSTUS8ZxHDyqfxu2LmLuTASLhbQNMMy?cluster=devnet), checked by the program itself.

<p align="center">
<a href="https://github.com/Ov3rkill15/CV_project"><img src="./assets/cv-project.svg" width="49%" alt="CV project: my CV site, with a Sui Move contract" /></a>
<a href="https://github.com/Ov3rkill15/Competitive-Programming"><img src="./assets/competitive-programming.svg" width="49%" alt="Competitive programming: algorithm notes and solutions" /></a>
</p>

## Stack

<img src="./assets/stack.svg" width="100%" alt="TypeScript, React, Next.js, Vue, Three.js, Tailwind, Go, Kotlin, Python, C++, Linux, Git" />
