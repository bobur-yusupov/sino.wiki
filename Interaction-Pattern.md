In **Sino** we chose **The Pull Model** that makes the system reliable to random worker pod crash. The **Orchestrator** drops a task into a **NATS JetStream** queue. The **Workers** are "subsribers". When a Worker finishes its current job and has free CPU/RAM, it "pulls" the next task from the queue.
- **The Benefit**: This is the **First Principle of Load Leveling**. If a user submits 100 jobs at once, the system doesn't crash; the queue just gets longer, and workers process them as fast as they can.

## Why Pull Model for Sino?
1. In research, data arrives in bursts. If 50 students finish a lab at 2:00 PM and all hit "Analyze", the Pull Model ensures the workers are not overwhelmed. They work at their own maximum capacity.
2. Graceful Degradation: If all Worker Pods crash, the "Tasks" stay safe in the **NATS** queue. As soon as we bring the workers back up, they start right where they left off.
3. Hetegeneous Workers: In the future, you might have a "GPU-Worker" for heavy ML and a "CPU-Worker" for simple math. In a Pull Model, the GPU-Worker only pulls tasks that are tagged for "GPU," while the CPU-workers handle the rest.

## Sino Interaction Loop

1. User connects nodes -> Orchestrator validates the DAG
2. Orchestrator publishes a "Job Event" to a NATS Subject (e.g. `sino.tasks.physics`)
3. NATS acknowledges receipt (persistence).
4. Compute Worker (Idle) sends a "Pull Request) to NATS
5. NATS delivers the tasks to exactly one worker
6. Compute Worker executes and publishes a "Success Event" to "sino.results"
