# Electrical Engineering Portfolio

## About Me

I am an Electrical Engineering student at Brigham Young University interested in circuit design, analog electronics, and hardware development. My goal is to pursue an engineering career where I can apply my knowledge of electrical circuits, signal processing, and electronic systems to solve practical problems.

This portfolio highlights projects from EC EN 340 Circuit Design 1 and demonstrates my development in circuit analysis, simulation, design, and testing. Each project includes an explanation of the engineering problem, my contributions, the results, and the skills I developed.

## Selected Projects

### 1. [Inverting Op-Amp Design](./op_amp_amplifier/README.md)

**Problem:** Develop an inverting operational amplifier and understand the relationship between input and output voltage.

**My Contribution:** Designed the circuit and applied the inverting amplifier gain equation.

**Result:** Developed a working circuit design and analyzed its expected amplification.

**What This Demonstrates:** Understanding of operational amplifier configurations, circuit analysis, and voltage gain.

### 2. [Laser Tag PCB](./laser_tag_board/README.md)

**Problem:** Develop a transmitter and receiver for a functional laser tag gun that receives player frequencies from a great distance and removes noise.
![receiver and transmitter schematic in KiCad](./images/laser_tag_kicad_sch.png)
**My Contribution:** Designed first simulation schematic for the receiver, tested physical components using oscilloscope, created the receiver and transmitter schematic in KiCad, and researched and incorporated all footprints, tracks, and measurements for the final PCB design.
![final PCB design](./images/laser_tag_pcb_design.png)
**Result:** Developed a working PCB that amplifies receiving player frequencies and minimizes noise through bandpass filter.

**What This Demonstrates:** Experience with oscilloscope testing, simulation, KiCad simulation plus PCB design, and low-pass and high-pass filters.
![oscilloscope testing](./images/laser_tag_receiver_oscope.png)


## Design Journey

At the beginning of this semester, I was still developing my ability to take circuit concepts from equations and turn them into complete engineering designs. I have become more comfortable analyzing circuits, calculating expected behavior, and using simulation to evaluate whether a design meets its intended purpose.

One challenge I encountered was with my breadboard testing. Initially, my simulation was using unrealistic values. This led me to change my whole simulation design before I created another working one. Then when I got to testing my physical replication with the oscilloscope I realized that I needed to revise what I declared as ground and virtual ground. This setback led to much wire rearrangement and clean up, but I eventually found that I had wired something wrong which led to my ground problems. After fixing this wire I again tested my design and found through the oscilloscope that my circuit was amplifying my desired frequencies and eliminating the noise.

Through this process, I learned that designing a circuit requires more than simply calculating component values. It requires testing assumptions, identifying problems, being willing to reevaluate, and making improvements based on actual results and data.

I can now approach circuit-design problems more independently and understand how analysis, simulation, and testing work together in the engineering process.

## BYU Aims Connection

One BYU Aim that connects with my experience in EC EN 340 is **Intellectually Enlarging**.

Throughout this semester, I have learned to apply theoretical concepts to practical engineering problems. Rather than simply memorizing equations, I have developed a better understanding of how circuits behave and how to use engineering tools to design and evaluate systems.

This experience reflects BYU's goal of developing students who can think critically, develop professional competence, and apply their education to real-world problems.

Another BYU Aim that was strengthened during this course is **Lifelong Learning and Service**.

Throughout this course, I learned that engineering requires more than just knowing how to design a circuit. It also requires being willing to learn from mistakes and continually improve my work. During my projects, I encountered problems that I did not immediately know how to solve. I had to research different approaches, test my designs, and make changes when something did not work as expected. This helped me become more comfortable with solving unfamiliar problems independently. I believe this connects to BYU's aim of becoming a lifelong learner because the skills I developed in this class will help me continue learning and improving as an engineer throughout my career.
