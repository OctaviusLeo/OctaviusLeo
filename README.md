# Symaedchit Octavius Leo

**Software engineer who builds LLM applications and tests AI agents.** I measure whether they work, and I publish the numbers, including the bad ones.

Java full-stack developer at Revature (Jun 2026–present): Spring Boot, GraphQL, Angular, CI/CD · B.S. Computer Engineering, Michigan State (Dec 2025) · Virginia

[LinkedIn](https://linkedin.com/in/symaedchit-octavius-leo) · [symaedchitleo@gmail.com](mailto:symaedchitleo@gmail.com)

The six 2026 projects below are personal projects. I directed an AI coding agent, which wrote most of the code from written specs with pass/fail checks. Every number comes from a script in the project's repository.

## AI agents and LLM systems

### [Agent Injection Bench](https://github.com/OctaviusLeo/Agent-Injection-Bench)

Tests whether AI agents obey instructions that an attacker hides in the emails and files they read, and what each defense costs.

- **Tested:** 4 models (Claude, GPT and two local Qwen models), 3 defenses against no defense, 8,640 scored cases.
- **Found:** with no defense, at most 3% of attacks worked. The injection filter lowered that by at most 2.3 points, but it cut success on normal tasks with no attack by 18 to 43 points.
- `Python` `AgentDojo` `Claude API` `OpenAI API` `llama.cpp`

### [Grounded QA Service](https://github.com/OctaviusLeo/Grounded-QA-Service)

Answers questions only from the documents it is given, cites a source for every sentence, and refuses when it is not sure.

- **Result:** the right passage was in the top 5 for 95.7% of questions, up from 84.7% with keyword search (150 questions).
- **Known gap:** it refused only 42% of the questions that the documents cannot answer.
- `Python` `FastAPI` `RAG` `Ollama` `Docker`

![Demo: the service streams an answer with citations, then refuses a question it cannot answer](https://raw.githubusercontent.com/OctaviusLeo/Grounded-QA-Service/main/docs/media/demo.gif)

### [Fine-Tune and Serve](https://github.com/OctaviusLeo/Finetune-And-Serve)

Fine-tunes a small open model to turn a spoken-style request into JSON, then shrinks it and serves it from one consumer GPU.

- **Result:** quality score (F1, best is 1) of 0.85, against 0.36 for prompting the same model. It keeps 0.846 after compression to 4 bits.
- **Load test:** 16 clients at once, with 95% of requests answered within 1.4 seconds.
- `Python` `PyTorch` `LoRA` `llama.cpp` `Docker`

## Robotics and simulation

- [**Autonomy Test Harness**](https://github.com/OctaviusLeo/Autonomy-Test-Harness): breaks a robot's laser sensor on purpose and checks if it still navigates. In 210 simulated runs (30 per condition), it finished every run with no fault, 80% with part of its view blocked and none when the sensor data froze. `ROS 2` `Gazebo` `Jenkins`
- [**Learned Opponents**](https://github.com/OctaviusLeo/Learned-Opponents): a driving policy trained in 4,096 parallel simulations and used as the opponent in an Unreal Engine game. With 200 ms of delay, training on varied conditions raised success from 13% to 90%. `PyTorch` `MuJoCo Warp`
- [**Sensor Sim Sandbox**](https://github.com/OctaviusLeo/Sensor-Sim-Sandbox): an Unreal Engine rover whose simulated sensors are checked against their settings, with 33 automated tests. Known gap: the motion sensor ran at 31 updates a second instead of 50. `C++` `ROS 2`

## Earlier work

- [**EMG arm-wrestling game**](https://github.com/OctaviusLeo/ECE-480-Team-12-TI-EMG-AWS) ([video](https://youtu.be/2_F4ziM3Mrs)): senior design project sponsored by Texas Instruments. I was the only software member of a team of four and wrote the C firmware.
- [rag-lite-tfidf-eval](https://github.com/OctaviusLeo/rag-lite-tfidf-eval): the search library that Grounded QA Service builds on.
- [cse482-reddit-events](https://github.com/OctaviusLeo/cse482-reddit-events), [robotics-2d-perception-control](https://github.com/OctaviusLeo/robotics-2d-perception-control), [ai-sim-rl-cartpole](https://github.com/OctaviusLeo/ai-sim-rl-cartpole): smaller projects in language processing, robot control and reinforcement learning.

## Skills

- **Languages:** Python, Java, C++, C, TypeScript, SQL
- **AI:** agent and LLM evaluation, RAG, prompt-injection testing, LoRA fine-tuning, PyTorch, llama.cpp, Ollama
- **Backend and delivery:** Spring Boot, Angular, REST, GraphQL, FastAPI, MongoDB, AWS, Docker, Kubernetes, Jenkins, GitHub Actions
- **Testing:** pytest, Hypothesis, JUnit 5, Cucumber
- **Robotics:** ROS 2, Gazebo, Unreal Engine 5, MuJoCo
