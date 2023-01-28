Assignment Submission Link: https://docs.google.com/document/d/1EQUa3cov1oj8WAGDkrjCmfxefixNPYlqgi_AzzmGqtA/edit?usp=sharing

Processor Terms Definitions:

1. Cache - A fast type of memory designed to increase the speed of the processor by holding information readily available. 

2. Clocking

3. ALU - Arithmetic Logic Unit, responsible for the logic comparisons and calculations of the computer.

4. Busses - Electronic lines that carry 1s and 0s throughout the processor. Number of lines is equal to the word size. Can be internal or external.

5. Pipelines - Separate groups of internal busses that operate simultaneously.

6. Graphics Processing Unit (GPU)

7. Processor Cooling

8. Chipsets

Processor Reading Notes:

Part 1: Processor Overview:
The processor, also called a central processing unit (CPU) or a microprocessor, is the main portion of the motherboard and is responsible for performing calculations, executing instructions, and coordinating input and output. It is aided by electronic chips that are made to exact specifications. A processor is pictured below.

![image](https://user-images.githubusercontent.com/122904467/215227522-fb8bd8fd-48ca-42a3-bb5d-b962c1a9a1fb.png)

Part 2: Processor Basics:
Processors come in multiple speeds, which are measured in gigahertz (GHz). Hertz is a measure of cycles per second, so one cycle per second is equal to one hertz. Buses are electronic lines in the processor that move around the data that the computer is using or computing. There are internal bus lines that move information around in the computer, and external lines that move information outside of the computer to be put somewhere else. Other parts of the processor are the ALU, control unit, registers, and I/O unit. The ALU is the arithmetic logic unit, which makes logical comparisons and does calculations for the computer. The control unit coordinates things in the processor, and the registers store bits to be processed. The I/O unit is responsible for data entering and exiting the processor. 
More bus lines mean the computer can move information faster. Below is an example of how the different amount of busses (like lanes on a road) can affect speed.

![image](https://user-images.githubusercontent.com/122904467/215229652-a2910e49-3cea-47e4-a6eb-8ef33837d4d8.png)

Pipelines are groups of busses that are running at the same time. Different pipelines can do different things. For example, if a computer is trying to upload a photo in one application and send a letter in another, the information would be traveling in different pipelines. 

Part 3: Cache: 
Cache memory is a type of memory designed to optimize the processor by holding short term information and constantly supplying it. There are 3 types of cache, L1, L2, and L3. L1 is integrated into the CPU, L2 is in the packaging but not in the CPU (on-die), and L3 is usually found in more powerful processors and is either in the housing or on the motherboard. Generally the more cache a system has the better it performs, but performance could also be related to the cache controller (the chip that manages the cache), system design, speed of the processor, and hard drive space. The image shows the hierarchy of data access (where it looks first for information).

![image](https://user-images.githubusercontent.com/122904467/215230744-e51d8bf2-0410-4b49-a3d4-6836072adc85.png)