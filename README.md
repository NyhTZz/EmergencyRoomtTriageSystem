# EmergencyRoomtTriageSystem
Emergency Room Triage System (Priority Queue)


Problem Situation
The Emergency Room (ER) of a hospital needs a Patient Triage System. Patients arrive with a name, condition, priority level, and arrival time.

Priority Codes:
1 = Critical (must be treated first)
2 = Serious
3 = Stable
4 = Minor
Patients with higher priority (lower number) are treated first.
If two patients have the same priority, the one who arrived earlier is treated first.
Your task is to simulate this triage system using a Priority Queue implemented with Java’s PriorityQueue.



Requirements
Implement the following features in Java:

Patient class with attributes:
String name
int priority
String condition
String arrivalTime
➝ Implement Comparable<Patient> so that the queue orders by priority first, then by arrival time.
ERQueue class with methods:
void arrive(String name, int priority, String condition, String time)
void treatNext() → removes and displays the next patient to be treated
void displayQueue() → prints the current queue in the format below
Expected Output Format
When displaying the queue, use this format:

 
=== UPDATED QUEUE ===
Patients Waiting: 5
 
1. [P1] Pedro Cruz - Head injury - NOW UNCONSCIOUS ⚠️ (23:52)
2. [P2] Carlos Mendoza - Compound fracture - leg (23:50)
3. [P2] Lisa Wang - Severe asthma attack (23:56)
4. [P3] Maria Santos - Deep laceration on arm (23:48)
5. [P4] Ana Lim - Sprained ankle (23:49)
 
 
When treating a patient:

 
>>> Treating patient now...
Treated: [P1] Pedro Cruz - Head injury - NOW UNCONSCIOUS ⚠️
Test Case
Run the following operations in your main method:

 
ERQueue er = new ERQueue();
 
er.arrive("Pedro Cruz", 1, "Head injury - NOW UNCONSCIOUS ⚠️", "23:52");
er.arrive("Carlos Mendoza", 2, "Compound fracture - leg", "23:50");
er.arrive("Lisa Wang", 2, "Severe asthma attack", "23:56");
er.arrive("Maria Santos", 3, "Deep laceration on arm", "23:48");
er.arrive("Ana Lim", 4, "Sprained ankle", "23:49");
 
er.displayQueue();
er.treatNext();
er.displayQueue();


Submission:

Upload your java files in github.
Submit with your repo link.
