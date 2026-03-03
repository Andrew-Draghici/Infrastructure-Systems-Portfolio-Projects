Enterprise Database & DevOps Engineering
**Focus:** Database Administration (DBA), Disaster Recovery, and Containerization  
**Academic Validation:** 74% (High Distinction) | Sheffield Hallam University

---

## 🗄️ Database Administration (SQL Server)
I served as the **Technical Lead** for data reporting and disaster recovery protocols for a simulated enterprise environment ("Sheffield Cycles").

### 🔹 Advanced Reporting & Stored Procedures (Task 06)
Designed complex T-SQL logic to provide real-time business intelligence.
* **Implementation:** Created the `VSTotalSalesByCustomer` stored procedure.
* **Logic:** Executed a 4-table relational join: 
  `tblCustomer` ➔ `tblSOHeader` ➔ `tblSOLine` ➔ `tblProduct`.
* **Outcome:** Automated the calculation of aggregate sales per customer, handling data normalization and type conversion.

### 🛡️ Disaster Recovery: Point-in-Time Recovery (Task 08)
Engineered a high-availability backup strategy to ensure zero data loss during critical system failures.
* **Protocol:** Implemented a sequence of Full Backups combined with **Transaction Log (.trn) Restores**.
* **Methodology:** Used `STOPAT` parameters to recover the database to the exact second before a simulated "poisoned data" corruption event.
* **Validation:** Verified integrity via a custom `PIT_Timestamps` audit table.



---

## 🐳 DevOps & Containerization (Docker)
Modernized legacy SQL infrastructure by migrating instances into isolated, portable Docker containers to improve deployment speed and consistency.

### 🔹 Persistent Containerized Environments (Task 11)
* **Storage Persistence:** Deployed SQL Server 2022 containers using **Bind Mounts** (`C:\DockerSQL\Backup`) to ensure data survived container teardowns.
* **Image Engineering:** Utilized the `docker commit` command to save a live, configured container as a new custom image: `sql_pubs_image`.
* **SQL Command Execution:**
  ```sql
  RESTORE DATABASE pubs
  FROM DISK = '/var/opt/mssql/backup/pubs.bak'
  WITH MOVE 'pubs' TO '/var/opt/mssql/data/pubs.mdf',
       MOVE 'pubs_log' TO '/var/opt/mssql/data/pubs_log.ldf',
       REPLACE;


## 🌐 Enterprise Network Architecture & Expert Defense
**Score:** 81% (High Distinction / 1st Class)
**Panel:** Dr. Jims Marchang | **Context:** Secure Network Services & Administration (SNSA)
![20251205_101609](https://github.com/user-attachments/assets/4cb74a99-279e-4ab4-829a-52d1f1744e44)

### 🏗️ Technical Infrastructure (The "Build")
I led the implementation of a hybrid enterprise environment designed for high availability and cross-platform interoperability.
* **Dual-Stack Directory Services:** Established a **Windows Server 2022** forest (`CANTOR.SHU`) utilizing both GUI and **Server Core** for a reduced attack surface.
* **Linux-Windows Interop:** Configured **CentOS Stream** and **Ubuntu** nodes to authenticate against the Windows Domain, managing the integration of BIND DNS and Linux-based DHCP.
* **Traffic Segmentation:** Orchestrated the networking of 6 concurrent virtual nodes, ensuring strict IP allocation and DNS resolution across the entire cluster.
![20251210_105728](https://github.com/user-attachments/assets/53de3013-c3f3-4967-afdc-609d1c1cc37c)

### 🛡️ Expert Defense & Vulnerability Assessment 
The core of our High First Class score came from the **20% Q&A defense**, where I personally addressed the security architecture.
* **Threat Modeling:** Investigated and discussed multi-layer threats, from DNS spoofing to brute-force attacks on Active Directory.
* **Defense-in-Depth:** Explained the implementation of GPOs (Group Policy Objects) for account lockout policies and restricted user permissions to mitigate internal data threats.
* **Interoperability Security:** Defended the choice of Linux-based DNS as a slave to the Windows master, highlighting the redundancy and security benefits of a mixed-OS infrastructure.

### 🏆 Key Assessment Feedback
According to the marking criteria, our project excelled because we were able to:
1. **Identify and Explain:** Clearly articulate every system and data vulnerability.
2. **Investigate and Assess:** Provide a critical analysis of threats within the network system, not just a surface-level description.


Enterprise Systems Administration (Full-Stack Virtualization)
**Module:** SNSA Task 2 – Systems Administration (Linux & Windows)
**Grade:** 74% (Distinction / High First Class for Technical Walkthrough)
**Hypervisor:** Proxmox VE 8.4.1

### 🔹 Bare-Metal Infrastructure & Node Management
I took 100% ownership of the hardware-level setup for this assessment, managing the entire lifecycle of a 6-node enterprise cluster.
![image-1765192738146](https://github.com/user-attachments/assets/765fce00-8aff-4826-b138-fc0fe2153eea)

**The Virtual Environment:**
* **Linux Infrastructure (Srv-1 & Srv-2):** Built using **CentOS Stream**. Configured a high-availability **BIND DNS** slave and a **DHCP server** providing dynamic IP allocation for a scope of 100 enterprise clients.
* **Windows Domain Control (Srv-3 & Srv-4):** Established a Windows Server 2022 forest.
    - **Srv-3:** Primary Domain Controller with Full Desktop Experience.
    - **Srv-4:** Secondary Domain Controller running on **Server Core** (CLI-only) to improve security and reduce the system's attack surface.
* **Multi-OS Endpoints:** Configured Windows 10 and **Ubuntu** desktop nodes, focusing on cross-platform resource sharing.
![image-1765191611495](https://github.com/user-attachments/assets/5617dccf-8bcc-48f6-8df1-d95efca9b923)


### 🔹 Advanced Implementation (The Technical Walkthrough)
My performance in the live walkthrough confirmed my ability to manage complex, real-world interoperability:
* **Linux-Windows Integration:** Successfully joined the **Ubuntu Linux client** to the Windows Active Directory domain (`CANTOR.SHU`) using SSSD, ensuring centralized identity management across different operating systems.
* **Security & Compliance (Task P):** Went beyond the standard requirements to implement:
    - **Account Lockout Policies:** Mitigating brute-force threats via Group Policy.
    - **Custom AUP Trigger:** Scripted a login notification that forced users to accept an "Acceptable Use Policy" webpage before accessing the network.

![image-1765192569930](https://github.com/user-attachments/assets/f93350ea-5b03-474b-82fe-9d511ee6b4ab)

### 💡 Engineering Resilience
While my final grade was a 74% Distinction due to a written exam, my **hands-on technical walkthrough** was flawless. This project proves my proficiency in **Production-Grade Systems Administration** and my ability to build secure, interoperable infrastructure from the ground up.



## IoT Assisted-Living Device (Smart Blind Stick)
**Objective:** Designing an embedded system to assist visually impaired individuals with real-time obstacle detection using the BBC Micro:bit ecosystem.

### 🔹 Technical Stack
* **Microcontroller:** **BBC Micro:bit v2** – Utilized for its integrated 5x5 LED matrix and low-power processing capabilities.
* **Sensor:** **HC-SR04 Ultrasonic Sensor** – Integrated via the Micro:bit GPIO pins to calculate "Time of Flight" for obstacle detection.
* **Audio Feedback:** Piezo Buzzer programmed with variable rhythms to provide auditory spatial mapping.

![20240229_223358](https://github.com/user-attachments/assets/180e60d9-8d1f-4d16-9536-1244127f5f3d)


### 🔹 Engineering Logic & Implementation
I developed a custom reactive algorithm that translates distance data into a multi-sensory feedback loop:
1. **Distance Processing:** The code triggers the ultrasonic sensor and measures the echo return time. I applied a mathematical constant (343m/s) to convert this into a precise centimeter readout.
2. **Visual Telemetry:** The **5x5 LED Matrix** was programmed to display a live "proximity map" or numerical distance, allowing for instant calibration during the demo.
3. **Variable Audio Rhythms:** - **Safe Zone:** Slow, intermittent beeps.
    - **Warning Zone:** Increasing frequency as objects approach.
    - **Critical Zone (<20cm):** A continuous high-pitched tone to signal an immediate collision risk.

![20240229_224842](https://github.com/user-attachments/assets/ba623f60-4384-4344-b8a3-47ba749db807)

### 🔹 Skills Demonstrated
* **Embedded C++/Python/MakeCode:** Proficient in writing event-driven code for microcontrollers.
* **Hardware Interfacing:** Experience with GPIO wiring, signal timing, and electronic component integration.
* **User-Centric Design:** Developed a solution specifically focused on accessibility and human-computer interaction (HCI).
