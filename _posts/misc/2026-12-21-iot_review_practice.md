---
layout: post
title: "COMP 3213 Internet of Things | Final Practice Exam"
tags: [期末复习]
permalink: /misc/iot_review_practice.html
---

[Course outline](/misc/iot_review_outline.html) · [Study guide](/misc/iot_review_guide.html) · [Section A](#a) · [Section B](#b) · [Section C](#c) · [Section D](#d) · [Solutions](#solutions)

**Work on a separate sheet.** Try the core paper without opening the study guide. Use a calculator for the numerical work. Show your assumptions, intermediate results and units. Keep extra digits until the last step. Report noninteger numerical answers to two decimal places unless a question asks for exact values. The time and mark allocations below are for self-assessment.

| Section | Tasks | Marks | Suggested time |
|---|---|---:|---:|
| A | 32 single-best-answer questions | 32 | 32 min |
| B | 8 short answers, 4 marks each | 32 | 40 min |
| C | 9 worked problems, 4 marks each | 36 | 48 min |
| **Core** | **A + B + C** | **100** | **120 min** |
| D | 11 extension problems, 2 marks each | 22 | 33 min |
| **Core + D** | **Full paper** | **122** | **153 min** |

For Section A, write one letter per question and put a question mark beside any guess. For Section B, a short labelled diagram can replace prose where appropriate. For Sections C and D, you may show an exact expression before rounding.

<a id="a"></a>

## Section A | Multiple choice

Choose one answer per question.

**A1.** A campus laundry service reports when each washer last started. It predicts that a machine is free 40 minutes later. One cycle pauses for 15 minutes when the door sensor fails. Which additional observation would most directly improve the availability estimate?

- A. The number of phones viewing the page
- B. The time when the washer first joined the network
- C. A timestamped cycle-complete signal from that washer
- D. The gateway's average packet size

**A2.** A parking service labels a bay as occupied even though an inspection shows it is empty. The positive class is “occupied.” How should the observation be recorded?

- A. False positive
- B. True negative
- C. False negative
- D. True positive

**A3.** In the historical example of The Thing, what played a role most similar to changing the electrical load of a backscatter tag?

- A. The date on which the gift was presented
- B. The identity of the person who received the gift
- C. The position of the receiving operator
- D. Motion of the diaphragm changing the cavity response

**A4.** Each of 200 forestry nodes knows its own satellite-derived coordinates. Researchers still receive no measurements from a valley after a relay stops working. Which explanation fits both observations?

- A. Satellite positioning requires every relay to forward an IP address first.
- B. A node can determine its position while lacking a working data path to the sink.
- C. Coordinates automatically include the most recent environmental reading.
- D. A relay is needed only to calibrate the satellite clock.

**A5.** A thermocouple follows $V=S(T_h-T_r)$ with constant positive $S$. The reference temperature rises by 6 °C while the hot junction stays fixed. An instrument continues to use the old reference temperature. What happens to its reported hot-junction temperature?

- A. It rises by 12 °C.
- B. It stays unchanged.
- C. It rises by 6 °C.
- D. It falls by 6 °C.

**A6.** A phone is lying level on a turntable. A researcher wants the rate at which the phone rotates about the vertical axis. Which reading most directly provides it?

- A. Barometric pressure
- B. The corresponding gyroscope component
- C. The total magnetic field strength
- D. The magnitude of gravitational acceleration

**A7.** A meter and its gateway agree on the byte layout and the transmission interval. The meter uses a field value of 1 for “valve closed,” while the gateway interprets 1 as “valve open.” Which protocol element disagrees?

- A. Semantics
- B. Timing
- C. Field width
- D. Field order

**A8.** During a wide-area outage, a greenhouse gateway continues to compare local humidity with a target and adjust the vents. Which capability explains the continued control?

- A. Increasing the address space with IPv6
- B. Moving archived readings to a cloud warehouse
- C. Executing the control logic at the edge
- D. Using a longer URL for each device

**A9.** A TCP sender writes two 25-byte reports in two calls. The receiving application obtains all 50 bytes in a single read. What should its designer do to separate future reports reliably?

- A. Interpret every socket read as one report.
- B. Use the known report length or another explicit framing rule.
- C. Treat every cumulative ACK as a report delimiter.
- D. Set the receive window equal to the number of reports.

**A10.** A receiver's application pauses and its TCP receive buffer fills. The path itself is lightly loaded. What can directly limit the sender in this situation?

- A. The number of embedded images in a page
- B. The maximum CUBIC window observed last week
- C. The application's preferred file extension
- D. A small advertised receive window

**A11.** A management client wants to inspect an archive's response headers before deciding whether to retrieve the contents. Which HTTP method is designed for this request?

- A. HEAD
- B. PUT
- C. POST
- D. GET with a larger receive window

**A12.** A browser stores a valid copy of a graph but must revalidate it. The server returns `304 Not Modified`. What should the browser do?

- A. Replace the graph with an empty response body.
- B. Follow a permanent redirect to a new graph URL.
- C. Reuse the stored representation after validation.
- D. Report that the graph is missing from the origin.

**A13.** A shopping site keeps the same cart after a laptop closes one TCP connection and opens another. Which pair best explains continuity across the two connections?

- A. An unchanged TCP sequence number and a short RTT
- B. A persistent receive window and a DNS answer
- C. A large MSS and an HTTP response body
- D. A stored site cookie and a matching server-side cart entry

**A14.** A lab wants several computers to open named files in one shared directory. The lab wants the storage appliance to manage the file system. Which option directly provides that interface?

- A. A separate directly attached disk in each computer
- B. A raw block volume presented to each host without a file service
- C. A network-attached storage service
- D. An access point that forwards frames only

**A15.** A data center has two synchronously mirrored disks. An employee accidentally deletes a week of readings, and the deletion appears on both disks. Which additional resource best addresses this incident?

- A. A recoverable backup from before the deletion
- B. More bandwidth between the mirrors
- C. A larger receive window on the database server
- D. An additional synchronous copy with the same retention behavior

**A16.** An equipment label says that a device uses AES-256. Which pair gives its data block size followed by its key size?

- A. 256 bits, 128 bits
- B. 128 bits, 256 bits
- C. 256 bits, 256 bits
- D. 64 bits, 256 bits

**A17.** A class uses $p=5$ and $q=13$ in a toy RSA example. Which candidate public exponent has a multiplicative inverse modulo $(p-1)(q-1)$?

- A. 6
- B. 9
- C. 12
- D. 11

**A18.** A client receives a long sequence of measurements over a protected connection. It needs to use each batch as soon as its integrity can be checked. Which design in the lecture's teaching model enables this?

- A. Divide the stream into individually authenticated records.
- B. Save one integrity value for the entire stream at shutdown.
- C. Attach an unprotected length to each group of records.
- D. Keep TCP sequence numbers constant throughout the transfer.

**A19.** A public bulletin must remain readable by everyone. Any reader should be able to verify the publisher's approval without acquiring the ability to issue approved bulletins. What fits these requirements?

- A. A plain checksum published alongside each bulletin
- B. A single MAC key distributed to every reader
- C. A publisher signature verifiable through a trusted public key
- D. Encryption under one shared key held by every reader

**A20.** A model runs on a wristband during a hike with no network coverage. It predicts an activity every minute and never changes its parameters. Which operation is taking place?

- A. Federated averaging
- B. On-device inference
- C. Global empirical risk minimization by a server
- D. Client selection for distributed training

**A21.** A coordinator accepts updates during a training round, combines them and deletes the individual reports immediately afterward. Which privacy principle is illustrated most directly by the deletion policy?

- A. Equal weighting of all devices
- B. Local deployment of the final model
- C. Ephemeral reports
- D. Selecting a larger number of clients

**A22.** A livestock farm needs a tag that can initiate a radio report at a scheduled time even when no nearby reader is energizing it. Which feature best supports that requirement?

- A. A longer database identifier
- B. An onboard power source and a transmitter
- C. An additional passive label with the same identifier
- D. A faster lookup table at the reader

**A23.** Two Bluetooth Classic devices agree on the same hopping sequence but disagree about the current slot index. Which symptom is most likely?

- A. Both devices receive identical packets in every slot.
- B. The hopping sequence automatically changes the device IDs.
- C. Each device starts transmitting on all 79 channels at once.
- D. The devices often tune to different channels at the same instant.

**A24.** A BLE proximity rule accepts a reading when $RSSI\ge-66$ dBm. In time order, a receiver reports −70, −66, −61 and −69 dBm. Which samples pass the rule?

- A. Samples 2 and 3
- B. Samples 1 and 4
- C. Sample 3 only
- D. Samples 1, 2 and 4

**A25.** Three Wi-Fi access points lie on one straight corridor centerline. Two candidate phone positions are mirror images across that line. Assume perfect distance measurements and no information about which side the phone is on. What can be concluded?

- A. The strongest AP uniquely selects the correct side.
- B. The two candidates have equal distances to all three APs.
- C. Rounding the distances to more decimal places resolves the ambiguity.
- D. Repeating a measurement at the middle AP supplies a new spatial constraint.

**A26.** A fingerprint database uses the column order AP1, AP2, AP3 and fills missing readings with −100 dBm. A scanner lists AP3 at −48 and then AP1 at −67. Which vector is ready for comparison?

- A. $(−67,−100,−48)$
- B. $(−48,−67,−100)$
- C. $(−67,0,−48)$
- D. $(−100,−48,−67)$

**A27.** A warehouse model outputs two continuous numbers giving horizontal coordinates. A second model outputs one of six named rooms. What are the two tasks, in order?

- A. Classification and regression
- B. Classification and graph generation
- C. Regression and dimensionality reduction
- D. Regression and classification

**A28.** A node originally has two neighbors with features $(1,2)$ and $(5,0)$. Its neighbor list is expanded to contain two copies of each vector. Which pair of aggregate results is correct?

- A. The mean doubles and the sum stays fixed.
- B. The mean and the sum both stay fixed.
- C. The mean stays fixed and the sum doubles.
- D. The mean halves and the sum stays fixed.

**A29.** A battery-powered relay receives a packet and chooses exactly one neighbor at random, including the node from which the packet arrived. Which outcome is possible even with perfect links?

- A. The packet returns to a previous relay and consumes extra hops.
- B. Every neighbor obtains its own forwarded copy immediately.
- C. The relay must wait for a cluster-head advertisement.
- D. The packet is guaranteed to follow a shortest path.

**A30.** A monitoring network runs LEACH. Member transmissions rarely collide, yet one device in each cluster uses far more energy because it collects reports and transmits to a distant station. What change most directly spreads this burden over time?

- A. Reuse the same cluster head in every round.
- B. Ask every member to send every reading straight to the base station.
- C. Give the cluster head a shorter identifier.
- D. Rotate the cluster-head role across rounds.

**A31.** A GEAR packet has reached its destination region. The query must reach nodes across that region. Which step belongs to the second phase described in the lecture?

- A. Send a copy back to the source after each hop.
- B. Elect a central head for the entire network.
- C. Divide the region into smaller areas and forward within them.
- D. Restrict forwarding to the single node closest to the region's center.

**A32.** A TEEN node has sent one high-temperature report. The receiver then sees no reports for an hour. No heartbeat or independent status service is available. Which inference is justified?

- A. The temperature must have returned to normal.
- B. Stable readings and a communication failure are both consistent with the silence.
- C. The node must have exhausted its battery.
- D. The temperature must have increased by exactly the soft threshold.

<a id="b"></a>

## Section B | Short answers

Answer each question in about four sentences or a labelled diagram. Each question is worth 4 marks.

**B1. A library skylight.** A motorized skylight should close when rain starts. A librarian can view its state and request maintenance. Describe one function in each of the four IoT layers. Include a measurement that would tell the librarian whether the skylight actually closed.

**B2. A vibration sensor.** A cart carries a differential MEMS accelerometer. During a test the proof mass shifts toward the left fixed electrode. Describe the physical reason for this relative displacement, the two capacitance changes, and the benefit and possible cost of low-pass filtering in this experiment.

**B3. A slow status panel.** A long video response and a short text response share a connection. In one experiment there is no packet loss. In another experiment a TCP segment is delayed. Explain how HTTP/1.1 response ordering, HTTP/2 framing and the transport underneath HTTP/2 affect the text. Identify one resource still shared by HTTP/3 streams on the same QUIC path.

**B4. From campus to a roaming network.** A tablet has associated with an enterprise Wi-Fi AP but has yet to complete authentication. Explain the roles of the AP and the authentication server, including the purpose of fresh challenges. Compare them with the roles of the visited MME and home HSS in the lecture's LTE model. Why might a service still use TLS after wireless access is protected?

**B5. A new activity model.** Three groups of watches produced training data. All three have the same mix of activities in the first experiment, but some watches have ten times as many examples. In a second experiment every watch has the same number of examples, yet the activity mix differs by group. In both experiments older watches are slower. Name each of these three challenges and explain one way the training process can reduce communication.

**B6. A museum exhibit.** The museum displays an ordinary passive inventory label beside a drawing of The Thing. Compare the source of energy, the physical quantity or mechanism that changes the returned signal in each system, and the information recovered at the receiver. Explain why receiving a label ID alone does not reveal the item's current temperature.

**B7. Indoor positioning.** Scan $r_1$ observes A at −54 dBm and B at −73 dBm. Scan $r_2$ observes B at −62 dBm and C at −80 dBm. Draw the weighted bipartite graph or list its nodes and weighted edges. Then compute the element-wise maximum of neighbor vectors $(2,7)$ and $(6,3)$ for a separate aggregation step. Explain how the updated representation could be used to estimate a floor.

**B8. Two messages in a forest.** In deployment I, a camera has a new image and first advertises a short description to its neighbors. In deployment II, a sink first asks for humidity readings in a specified range. Identify the two protocols. Explain what triggers transfer of the full image in I, and how the return direction and preferred route are established in II.

<a id="c"></a>

## Section C | Worked problems

Each problem is worth 4 marks. Use decimal network units and 8 bits per byte. State any additional assumptions you need.

### C1. Calibrating an accelerometer

A symmetric sensor has an overlapping area of $0.60\,\mathrm{mm^2}$ on each side, an initial gap of $3.0\,\mu\mathrm m$ on each side and a dielectric permittivity of $9.0\times10^{-12}\,\mathrm{F/m}$. The gap on side 1 becomes smaller. The measured difference $C_1-C_2$ is $+0.12\,\mathrm{pF}$. Take $k=24\,\mathrm{N/m}$ and $m=1.2\times10^{-6}\,\mathrm{kg}$.

1. Compute the initial capacitance of one side in pF.
2. Use the small-displacement approximation to estimate $x$ in micrometers and the magnitude of acceleration in $\mathrm{m/s^2}$.
3. Use a ratio to check whether the displacement is small compared with the gap.

### C2. A gap in a TCP byte stream

The client sends an initial SYN with sequence number 900. The server chooses initial sequence number 4000. No data is carried in the three handshake messages. After the handshake, the client sends consecutive payloads of 80, 30 and 50 bytes, in that order. The server receives the first and third segments before the second, retains out-of-order data, and sends a cumulative ACK after each arrival.

1. Give the sequence and acknowledgment numbers in the server's SYN+ACK and in the client's final handshake ACK.
2. Give the starting byte sequence number of each data segment.
3. Give the three cumulative acknowledgment numbers in arrival order. Ignore sequence-number wraparound.

### C3. Two congestion events

Use the lecture's simplified CUBIC model, with $C=0.5$, $\beta=0$ and initial $W_{max}=108$ segments. A second loss occurs 3 seconds after the first. At each loss, take the current window as the new maximum and restart the clock. Ignore minimum-window and fast-convergence rules.

1. Find the original value of $K$ and the window immediately before the second loss.
2. Find the new $K'$ and the window 2 seconds after the second loss. Keep intermediate precision.

### C4. A dashboard and its access link

A dashboard has a base HTML object of 20 kB and three referenced objects of 10, 30 and 40 kB, all on one server. The RTT is 50 ms and the transmission rate is 8 Mbit/s. Ignore DNS, TLS, queueing, processing, request bytes and connection teardown. The client starts with no open connection. It must read the HTML before requesting the other objects.

1. Find the total time using one persistent HTTP/1.1 connection without pipelining.
2. Find the total time using one persistent connection with ideal pipelining of the referenced requests. Responses share the same 8 Mbit/s link.
3. In a separate workload with equal-size objects, the offered traffic is 6 Mbit/s on an 8 Mbit/s access link. What minimum local hit rate keeps external utilization at or below 45%? At that hit rate, what is the mean delay if a hit takes 10 ms and a miss takes 510 ms?

### C5. Checking a datagram

For a simplified checksum exercise, the only nonzero 16-bit words to include before inserting the checksum are `0xBCA7` and `0x7349`. The checksum field is initially zero.

1. Show the ordinary sum, the end-around carry and the final 16-bit Internet checksum in hexadecimal.
2. Verify the result by including the checksum in the sum. How many bytes does the UDP length field report for a separate datagram with a 37-byte application payload and no extra data?

### C6. A toy RSA round trip

Use $p=7$, $q=13$, $e=7$ and the message $m=5$. Work only with the textbook integer model.

1. Find $n$ and $z=(p-1)(q-1)$. Explain why the proposed $e$ is valid.
2. Find the smallest positive private exponent $d$ satisfying the lecture rule.
3. Calculate the ciphertext. Recover the original integer using modular squaring and multiplication. Show enough intermediate remainders for another student to check your work.

### C7. Two coordinates of a federated model

The common starting parameter vector is $(4,10)$. Three clients return **local parameter vectors after training**. Only these clients participate.

| Client | Samples | Returned vector |
|---|---:|---|
| P | 30 | $(6,8)$ |
| Q | 50 | $(2,14)$ |
| R | 20 | $(9,7)$ |

1. Compute the sample-weighted new global vector.
2. Compute the average update relative to the common starting vector.
3. Find the equally weighted client average and explain why it differs from the sample-weighted result.

### C8. Position from three access points

APs A, B and C are at $(0,0)$, $(8,0)$ and $(0,6)$ meters. All three reference levels are −40 dBm at 1 m. Use the path-loss model $d=10^{(P_{1m}-RSSI)/(10\alpha)}$ meters with $\alpha=2$. A reading from A is $-40-10\log_{10}(13)$ dBm. The estimated distances to B and C are $\sqrt{45}$ m and $\sqrt{13}$ m, respectively.

1. Obtain the distance to A and write the three circle equations.
2. Eliminate the quadratic terms and solve for the phone's coordinates.
3. A fourth AP provides a noisy measurement that is inconsistent with the first three. State the minimization objective of the lecture's linear least-squares approach.

### C9. A threshold trace

A TEEN node uses $HT=30\,^\circ\mathrm C$ and $ST=2\,^\circ\mathrm C$, **both inclusive**. It sends the first sample achieving HT. For each later sample, the current value must be at least HT and its absolute difference from the **last transmitted value** must be at least ST. A sample below HT does not clear the saved value. There is no heartbeat.

| Sample number | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Reading (°C) | 28 | 30 | 32 | 33 | 31 | 29 | 30 | 32 | 35 | 33 |

1. List the numbers and values of all samples sent. Show the saved value after every sample.
2. Explain the decisions at samples 3 and 6.
3. Each reading costs 3 mJ and each transmission costs 7 mJ. Calculate the sensing, transmission and total energy for one sequence. If this sequence repeats five times with the saved value retained between repetitions, find the remaining energy from a 500 mJ battery and state whether one further complete repetition fits.

<a id="d"></a>

## Section D | Extension problems

Score these eleven problems separately. Each is worth 2 marks.

**D1. Alarm quality.** Of 2,000 storage units, 80 are faulty. A detector flags 72 of the faulty units and 2.5% of the sound units. Calculate the expected number of false alarms and the fraction of all alarms that indicate a real fault, using expected counts.

**D2. Linearization.** In a symmetric differential capacitor, $C_1=7.5$ pF and $C_2=4.5$ pF. Use the exact ratio of difference to sum to obtain the magnitude of $x/d$. What percentage error does the small-displacement expression for the difference introduce, relative to the exact value?

**D3. Which window limits the sender?** Use the simplified model with $W_{max}=100$ segments, $C=0.8$ and $\beta=0.5$. Evaluate $K$ and $W(5)$. At that instant, MSS is 1,200 bytes, the advertised receive window is 84,000 bytes and 60,000 bytes are in flight. How many additional full segments fit immediately?

**D4. Mixed object sizes.** Each second a proxy receives requests for eight 25-kbit charts and two 400-kbit recordings. All charts hit locally and both recordings miss. Find the request hit rate, the byte hit rate and the external utilization on a 2 Mbit/s link.

**D5. Duplicate operations.** A motor starts at level 2. Compare the final levels after two deliveries of “set level to 4” and two deliveries of “increase level by 2.” Assume there is no upper limit. Which operation has an idempotent effect on the level? If every accepted command also creates a paid work order, give one application design that prevents a second charge for the same logical order.

**D6. Missing participants.** A training round receives local scalar parameters 1 and 7 from clients with 40 and 60 samples. A third client with 100 samples, representing the only night-shift site, misses the deadline. Compute the sample-weighted model using only returned reports. Explain one risk if the same site repeatedly misses the deadline.

**D7. Beacon lifetime.** A beacon draws 10 mA for 20 ms every 2 seconds and 0.01 mA otherwise. Its battery is rated at 600 mAh. Estimate the duty cycle, average current and ideal lifetime in days. Identify one assumption that could make this estimate optimistic. Give the current to four decimal places.

**D8. Two ways to weight a location.** Reference points lie at $x=2$ m and $x=14$ m. Their feature distances from a query are 1 and 3. Find the inverse-distance-weighted coordinate. In a separate probabilistic model, the two locations have likelihoods 0.8 and 0.2 and priors 0.1 and 0.9. Normalize the two posterior scores and identify the more likely point.

**D9. How far can information travel?** In a graph with exactly the edges $r_1$–A, $r_1$–B and $r_2$–B, nodes update synchronously using only the previous layer's immediate neighbors and their own features. Starting from features local to each node, how many layers are needed for $r_2$ to influence $r_1$? Describe a data split that tests whether the resulting location model works on a different day.

**D10. Energy and heartbeats.** A node takes 120 readings. It sends six event reports and schedules four heartbeats. One heartbeat coincides with an event and is merged into that report. Sensing costs 2 mJ per reading and each transmitted packet costs 8 mJ. Find the total energy and the percentage saved compared with sending every reading individually with no extra heartbeats. Ignore all other costs.

**D11. Two readings of a threshold rule.** A TEEN node uses $HT=25\,^\circ\mathrm C$ and $ST=3\,^\circ\mathrm C$. For one experiment, both limits are inclusive and each cycle starts with no saved report. Each cycle reads $25,28,31,28\,^\circ\mathrm C$. A second experiment uses the same readings and HT but requires the absolute change to be **strictly greater** than ST; the saved value still changes only after a report. Each reading costs 2 mJ and each transmission costs 6 mJ. The node has 500 mJ and repeats the same cycle. Determine the reports per cycle under each rule and the maximum number of complete cycles each rule can sustain. Give one reason the rule with fewer reports may be less useful in practice.

---

**End of questions.** Record your responses before scrolling to the key.

| Marks | A / 32 | B / 32 | C / 36 | Core / 100 | Extension / 22 |
|---|---|---|---|---|---|
| First attempt | | | | | |
| Retest | | | | | |

---

<a id="solutions"></a>

# Solutions and marking guide

Give one mark per correct choice in Section A. In Sections B–D, accept equivalent reasoning and award credit for a correct method carried through after a minor arithmetic error. Links lead to the corresponding study units.

## A | Answer key with reasons

| Item | Key | Reason and review unit |
|---|:---:|---|
| A1 | C | Completion is direct evidence that a cycle ended. Elapsed time alone misses pauses. [2.1](/misc/iot_review_guide.html#s2-1) and [2.3](/misc/iot_review_guide.html#s2-3) |
| A2 | A | The report is positive and the actual class is negative. [2.2](/misc/iot_review_guide.html#s2-2) |
| A3 | D | Diaphragm motion modulates the response of the cavity, carrying information in the reflected signal. [2.4](/misc/iot_review_guide.html#s2-4) |
| A4 | B | Finding a coordinate and delivering it to another system require distinct capabilities. [2.5](/misc/iot_review_guide.html#s2-5) |
| A5 | D | The measured difference drops by 6 °C. Adding the unchanged old reference leaves the result 6 °C too low. [3.2](/misc/iot_review_guide.html#s3-2) |
| A6 | B | A gyroscope reports angular velocity about its axes. [3.5](/misc/iot_review_guide.html#s3-5) |
| A7 | A | The devices agree on the field layout but assign opposite meanings to the same value. [4.1](/misc/iot_review_guide.html#s4-1) |
| A8 | C | The local decision loop can operate independently of the remote service. [4.2](/misc/iot_review_guide.html#s4-2) |
| A9 | B | TCP delivers a byte stream. An application framing rule recovers the reports from that stream. [4.3](/misc/iot_review_guide.html#s4-3) |
| A10 | D | The advertised window communicates receiver capacity even when the network has spare bandwidth. [4.3](/misc/iot_review_guide.html#s4-3) |
| A11 | A | HEAD returns the relevant headers without the response content. [4.6](/misc/iot_review_guide.html#s4-6) |
| A12 | C | A 304 response lets the browser reuse its local representation. A validation round trip still occurred. [4.8](/misc/iot_review_guide.html#s4-8) |
| A13 | D | A site can associate later requests carrying a cookie with a stored cart across transport connections. [4.7](/misc/iot_review_guide.html#s4-7) |
| A14 | C | NAS provides file-level access. A raw SAN volume presents blocks that a host can manage. [5.1](/misc/iot_review_guide.html#s5-1) |
| A15 | A | A previous recoverable version can restore the lost records. Synchronous copies propagate the deletion. Keeping the service online and recovering intact historical data are different goals. [5.1](/misc/iot_review_guide.html#s5-1) and [5.2](/misc/iot_review_guide.html#s5-2) |
| A16 | B | AES uses 128-bit blocks. The suffix 256 specifies the key length. [5.3](/misc/iot_review_guide.html#s5-3) |
| A17 | D | $z=4\times12=48$. Of these candidates, only 11 has greatest common divisor 1 with 48. [5.4](/misc/iot_review_guide.html#s5-4) |
| A18 | A | Each record can be authenticated before its contents are used. [5.8](/misc/iot_review_guide.html#s5-8) |
| A19 | C | Readers can check a signature with a certified public key. The publisher retains the private signing key. [5.7](/misc/iot_review_guide.html#s5-7) |
| A20 | B | The device applies an existing model to new observations. Training would update the parameters. [5.11](/misc/iot_review_guide.html#s5-11) |
| A21 | C | Ephemeral reports limit the time for which individual contributions are retained. [5.11](/misc/iot_review_guide.html#s5-11) |
| A22 | B | A local energy source can supply an active transmitter between reader visits. [6.2](/misc/iot_review_guide.html#s6-2) |
| A23 | D | The sequence and its timing both matter. A slot mismatch can put the endpoints on different frequencies. [6.3](/misc/iot_review_guide.html#s6-3) |
| A24 | A | Equality passes. The reading −61 dBm also passes because it is stronger than −66 dBm. [7.1](/misc/iot_review_guide.html#s7-1) and [7.2](/misc/iot_review_guide.html#s7-2) |
| A25 | B | Reflection across the AP line preserves the distance to every point on that line. [7.3](/misc/iot_review_guide.html#s7-3) |
| A26 | A | Align by AP identity and put the missing value in the AP2 column. [7.4](/misc/iot_review_guide.html#s7-4) |
| A27 | D | Continuous coordinates are regression targets. Named rooms are classes. [7.5](/misc/iot_review_guide.html#s7-5) |
| A28 | C | The original sum is $(6,2)$ and the new sum is $(12,4)$. Both means are $(3,1)$. [7.7](/misc/iot_review_guide.html#s7-7) |
| A29 | A | This flat routing scheme makes a local choice at every hop. A random walk can revisit a previous node even if every transmission succeeds. [8.1](/misc/iot_review_guide.html#s8-1) and [8.2](/misc/iot_review_guide.html#s8-2) |
| A30 | D | Rotation distributes the additional reception, aggregation and long-range transmission costs. [8.4](/misc/iot_review_guide.html#s8-4) |
| A31 | C | Once in the target region, GEAR uses recursive geographic forwarding to cover it. [8.6](/misc/iot_review_guide.html#s8-6) |
| A32 | B | Both an unchanged event state and loss of connectivity can produce the same absence of reports. [8.5](/misc/iot_review_guide.html#s8-5) |

## B | Model answers and partial credit

Each numbered point is worth 1 mark. Equivalent examples earn credit if the stated mechanism is correct.

### B1. A library skylight · [1.1](/misc/iot_review_guide.html#s1-1) · [3.1](/misc/iot_review_guide.html#s3-1) · [6.1](/misc/iot_review_guide.html#s6-1)

1. At the perception layer a rain sensor detects water, a motor moves the skylight and a limit switch reports actual closure.
2. The network carries readings, commands and the return status between the skylight, gateway and service.
3. Processing logic evaluates the rain measurement, issues a close command and checks for confirmation within a time limit.
4. The application shows the confirmed state or a warning and lets the librarian request maintenance. A sent command alone is insufficient evidence of closure.

### B2. A vibration sensor · [3.3](/misc/iot_review_guide.html#s3-3) · [3.4](/misc/iot_review_guide.html#s3-4) · [3.5](/misc/iot_review_guide.html#s3-5)

1. The housing accelerates with the cart. Inertia causes the suspended mass to move relative to the housing against the elastic support.
2. The smaller left gap raises the left capacitance and the larger right gap lowers the right capacitance, since $C=\varepsilon A/d$.
3. A low-pass filter suppresses high-frequency noise when the useful motion is slow.
4. If the desired vibration itself is near or above the cutoff, filtering can attenuate it and lead to an underestimate of its amplitude.

### B3. A slow status panel · [4.9](/misc/iot_review_guide.html#s4-9) · [4.10](/misc/iot_review_guide.html#s4-10)

1. HTTP/1.1 pipelined responses on one connection follow request order, so a long first response can hold up the text.
2. HTTP/2 can place short text frames among the video frames, letting the text finish earlier when the path is healthy.
3. A missing TCP byte range can still stall delivery of later bytes for every HTTP/2 stream on that connection.
4. HTTP/3 uses independently ordered QUIC streams. They still share the congestion budget and bandwidth of the path.

### B4. From campus to a roaming network · [5.6](/misc/iot_review_guide.html#s5-6) · [5.9](/misc/iot_review_guide.html#s5-9) · [5.10](/misc/iot_review_guide.html#s5-10)

1. The AP provides the local radio link and relays authentication traffic. Association alone does not establish the user's credentials.
2. The AS participates in authentication and helps establish session key material. Fresh challenges bind the proof to the current exchange, so an old proof is insufficient.
3. In the LTE model the home HSS supplies authentication material and an expected response. The visited MME compares the device response with that expected value.
4. Wireless link protection ends at the wireless infrastructure. TLS can continue protecting the application exchange to the intended remote service.

### B5. A new activity model · [5.11](/misc/iot_review_guide.html#s5-11) · [5.12](/misc/iot_review_guide.html#s5-12)

1. Different sample counts create an unbalanced data set. Counts alone provide no evidence of a different activity distribution.
2. Different activity distributions across devices are an example of non-IID data even with equal counts.
3. Variation in computing speed is system heterogeneity.
4. A client can perform several local SGD steps before sending an update, or the server can select a subset of devices per round. Either can reduce communication per amount of local work.

### B6. A museum exhibit · [2.4](/misc/iot_review_guide.html#s2-4) · [6.2](/misc/iot_review_guide.html#s6-2)

1. Both examples depend on incident radio energy. An ordinary passive label can also harvest that energy to run its chip.
2. Acoustic motion changed the cavity response in the historical example. A backscatter inventory tag changes its electrical load according to stored data.
3. The former carried a varying acoustic signal. The label returns coded digital information such as an inventory number.
4. An identifier links to a record. A current temperature requires a separate, timely temperature observation or a tag with that sensing capability.

### B7. Indoor positioning · [7.6](/misc/iot_review_guide.html#s7-6) · [7.7](/misc/iot_review_guide.html#s7-7)

1. The two partitions contain $\{r_1,r_2\}$ and $\{A,B,C\}$. B is a single shared node.
2. The four weighted edges are $(r_1,A,-54)$, $(r_1,B,-73)$, $(r_2,B,-62)$ and $(r_2,C,-80)$. The weights represent RSSI in dBm.
3. The element-wise maximum is $(6,7)$. Each component can come from a different neighbor.
4. Combine the aggregate with the node's own representation, then use a classifier trained on floor labels or compare the resulting embedding with labeled floor examples.

### B8. Two messages in a forest · [8.3](/misc/iot_review_guide.html#s8-3) · [8.7](/misc/iot_review_guide.html#s8-7)

1. The camera initiates SPIN. The sink initiates Directed Diffusion in deployment II.
2. In SPIN the advertisement describes the image. A neighbor that needs it sends REQ, prompting DATA.
3. In Directed Diffusion, interest propagation establishes gradients pointing toward neighbors from which the interest arrived.
4. Matching data explores candidate paths. The requester reinforces a high-quality path and unused alternatives can fade.

## C | Worked solutions

### C1. Calibrating an accelerometer · [3.4](/misc/iot_review_guide.html#s3-4) · [3.5](/misc/iot_review_guide.html#s3-5)

1. **1 mark.** $A=0.60\times10^{-6}\,\mathrm{m^2}$ and $d=3.0\times10^{-6}\,\mathrm m$. Hence $C_0=\varepsilon A/d=1.8\times10^{-12}\,\mathrm F=1.80\,\mathrm{pF}$.
2. **1 mark.** $\Delta C\approx2C_0x/d$, so $x=d(0.12)/(2\times1.8)=0.10\,\mu\mathrm m=1.0\times10^{-7}\,\mathrm m$. The movement is toward side 1.
3. **1 mark.** $a=kx/m=24(1.0\times10^{-7})/(1.2\times10^{-6})=2.00\,\mathrm{m/s^2}$.
4. **1 mark.** $x/d=0.10/3.0\approx0.0333$, about 3.33% of the original gap. Its square is about 0.00111, supporting the approximation.

### C2. A gap in a TCP byte stream · [4.3](/misc/iot_review_guide.html#s4-3)

- **1 mark** for the handshake. The server sends `Seq=4000, Ack=901`. The client sends `Seq=901, Ack=4001`. Each SYN consumes one sequence position.
- **1 mark** for the starts. The three payloads start at 901, 981 and 1011. A pure ACK consumes no sequence positions.
- **2 marks** for the ACK trace and the reason for the repeated ACK.

| Arrival | Byte range just received | Next byte missing | Cumulative ACK |
|---|---|---|---|
| First segment | 901–980 | 981 | 981 |
| Third segment | 1011–1060 | 981 | 981 |
| Second segment | 981–1010 | 1061 | 1061 |

The last arrival fills the gap, so the previously buffered third segment now belongs to the contiguous prefix.

### C3. Two congestion events · [4.4](/misc/iot_review_guide.html#s4-4)

Each line is worth 1 mark. The clock is local to each loss event.

1. $K=\sqrt[3]{108/0.5}=6.00$ s.
2. $W(3)=108+0.5(3-6)^3=94.50$ segments.
3. $K'=\sqrt[3]{94.5/0.5}=\sqrt[3]{189}\approx5.74$ s.
4. $W'(2)=94.5+0.5(2-\sqrt[3]{189})^3\approx68.37$ segments. The second curve starts from its own loss time.

### C4. A dashboard and its access link · [4.5](/misc/iot_review_guide.html#s4-5) · [4.8](/misc/iot_review_guide.html#s4-8)

The four objects total 100 kB, or 800 kbit. The shared serialization time is $800/8000=0.10$ s, or 100 ms.

1. **1 mark.** One handshake plus four request waits gives $5(50)+100=350$ ms.
2. **1 mark.** One handshake, one HTML request and one pipelined batch give $3(50)+100=250$ ms. The shared link still has to carry all four bodies.
3. **1 mark.** $(1-h)6/8\le0.45$ gives $1-h\le0.60$, hence a minimum hit rate of **40%**.
4. **1 mark.** Mean delay is $0.40(10)+0.60(510)=310$ ms.

### C5. Checking a datagram · [4.10](/misc/iot_review_guide.html#s4-10)

1. **1 mark.** The raw sum is `0xBCA7 + 0x7349 = 0x12FF0`.
2. **1 mark.** Wrap the high carry to obtain `0x2FF0 + 1 = 0x2FF1`. The complement is `0xFFFF − 0x2FF1 = 0xD00E`.
3. **1 mark.** Adding the checksum to the wrapped sum gives `0x2FF1 + 0xD00E = 0xFFFF`, as required.
4. **1 mark.** The UDP length is $37+8=45$ bytes. This counts the UDP header and its payload.

### C6. A toy RSA round trip · [5.4](/misc/iot_review_guide.html#s5-4) · [5.5](/misc/iot_review_guide.html#s5-5)

1. **1 mark.** $n=7\times13=91$ and $z=6\times12=72$. The exponent 7 is relatively prime to 72.
2. **1 mark.** $7d=1+3(72)=217$ gives $d=31$. It is the smallest positive solution, since inverses are unique modulo 72 and $0<31<72$.
3. **1 mark.** $5^2\equiv25$ and $5^4\equiv79\pmod{91}$. Thus $c=5^7\bmod91=(79\times25\times5)\bmod91=47$.
4. **1 mark.** Square each remainder and reduce modulo 91 to build the following table. Since $31=16+8+4+2+1$, the product of all five entries modulo 91 gives **5**.

| Power of 47 | 1 | 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|
| Remainder modulo 91 | 47 | 25 | 79 | 53 | 79 |

### C7. Two coordinates of a federated model · [5.12](/misc/iot_review_guide.html#s5-12)

1. **1 mark.** There are 100 examples, giving weights 0.30, 0.50 and 0.20.
2. **1 mark.** The first coordinate is $0.3(6)+0.5(2)+0.2(9)=4.6$. The second is $0.3(8)+0.5(14)+0.2(7)=10.8$. The new global vector is **(4.6, 10.8)**.
3. **1 mark.** Subtracting the initial vector gives the average update $(4.6,10.8)-(4,10)=(0.6,0.8)$.
4. **1 mark.** Equal client weighting gives $(17/3,29/3)\approx(5.67,9.67)$. It gives the smallest client as much influence as the largest, while sample weighting gives each example equal influence in the average.

### C8. Position from three access points · [7.3](/misc/iot_review_guide.html#s7-3)

1. **1 mark.** $P_{1m}-RSSI=10\log_{10}(13)$, so $d_A=10^{\log_{10}(13)/2}=\sqrt{13}$ m.
2. **1 mark.** The equations are $x^2+y^2=13$, $(x-8)^2+y^2=45$ and $x^2+(y-6)^2=13$.
3. **1 mark.** Subtract the first from the second to obtain $-16x+64=32$, so $x=2$. Subtract the first from the third to obtain $-12y+36=0$, so $y=3$. The point is **(2, 3) m**.
4. **1 mark.** Stack the differenced linear equations and minimize $\lVert Au-b\rVert_2^2$ over the coordinate vector $u$. With full column rank, the lecture solution is $\hat u=(A^TA)^{-1}A^Tb$.

### C9. A threshold trace · [8.5](/misc/iot_review_guide.html#s8-5) · [8.8](/misc/iot_review_guide.html#s8-8)

| Sample | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Reading (°C) | 28 | 30 | 32 | 33 | 31 | 29 | 30 | 32 | 35 | 33 |
| Send? | No | Yes | Yes | No | No | No | Yes | Yes | Yes | Yes |
| Saved after sample | None | 30 | 32 | 32 | 32 | 32 | 30 | 32 | 35 | 33 |

- **1 mark** for samples 2, 3, 7, 8, 9 and 10, carrying 30, 32, 30, 32, 35 and 33 °C.
- **1 mark** for the saved row. It changes only on transmission, and the saved 33 °C at sample 10 is retained into the next repetition.
- **1 mark** for both boundary decisions. Sample 3 differs by exactly 2 °C, which passes the inclusive soft test. Sample 6 differs by 3 °C from the last report but is below HT, so it is not sent.
- **1 mark** for the energy and battery result. One sequence costs $10(3)+6(7)=72$ mJ. Five cost 360 mJ, leaving **140 mJ**. A sixth complete repetition does fit and leaves 68 mJ.

## D | Extension solutions

### D1. Alarm quality · [X01](/misc/iot_review_guide.html#x01)

- **1 mark.** The number of sound units is $2{,}000-80=1{,}920$. Expected false alarms are $1{,}920(0.025)=48$.
- **1 mark.** The expected-count fraction is $72/(72+48)=0.60$, or **60%**. The denominator counts all alarms.

### D2. Linearization · [X02](/misc/iot_review_guide.html#x02)

- **1 mark.** $\lvert x\rvert/d=\lvert C_1-C_2\rvert/(C_1+C_2)=3/12=0.25$.
- **1 mark.** The linear result divided by the exact result is $1-(x/d)^2$. It underestimates the magnitude of the difference by **6.25%** relative to the exact result.

### D3. Which window limits the sender? · [X03](/misc/iot_review_guide.html#x03)

- **1 mark.** $K=\sqrt[3]{100(1-0.5)/0.8}=\sqrt[3]{62.5}\approx3.97$ s. The window is $100+0.8(5-K)^3\approx100.88$ segments.
- **1 mark.** The receive window limits the total to 84,000 bytes. The remaining space is $84{,}000-60{,}000=24{,}000$ bytes, enough for **20 full segments**.

### D4. Mixed object sizes · [X04](/misc/iot_review_guide.html#x04)

- **1 mark.** The request hit rate is $8/10=80\%$. Chart traffic is 200 kbit/s out of 1,000 kbit/s, giving a byte hit rate of **20%**.
- **1 mark.** The access link carries 800 kbit/s of recordings, so utilization is $800/2000=40\%$.

### D5. Duplicate operations · [X05](/misc/iot_review_guide.html#x05)

- **1 mark.** Setting the level twice gives $2\to4\to4$. Incrementing twice gives $2\to4\to6$. Setting the level has an idempotent effect on the level.
- **1 mark.** Assign one stable business order ID to the logical request. Record its processing and charge consistently, and return the stored result for a repeated order ID. This also covers a retry after a lost reply.

### D6. Missing participants · [X06](/misc/iot_review_guide.html#x06)

- **1 mark.** The two participating clients contribute $(40\times1+60\times7)/(40+60)=4.6$.
- **1 mark.** Persistent exclusion leaves the night shift underrepresented. Correct normalization over returned samples cannot supply evidence from that missing distribution.

### D7. Beacon lifetime · [X07](/misc/iot_review_guide.html#x07)

- **1 mark.** $D=0.020/2=1\%$ and $\bar I=0.01(10)+0.99(0.01)=0.1099$ mA.
- **1 mark.** Ideal lifetime is $600/(0.1099\times24)\approx227.48$ days. This assumes all rated capacity is usable and ignores losses such as self-discharge or additional startup energy. Any one valid limitation earns the explanation credit.

### D8. Two ways to weight a location · [X08](/misc/iot_review_guide.html#x08)

- **1 mark.** Inverse distances give weights in the ratio $3:1$. The estimate is $(3\times2+14)/4=5$ m.
- **1 mark.** The scores are $0.8(0.1)=0.08$ and $0.2(0.9)=0.18$. Dividing by 0.26 gives **30.77% and 69.23%**. The point at 14 m has the greater posterior probability.

### D9. How far can information travel? · [X09](/misc/iot_review_guide.html#x09)

- **1 mark.** Two layers are necessary. B first receives information from $r_2$. In the next layer $r_1$ can receive B's updated representation.
- **1 mark.** Train and fit preprocessing on scans from one day or set of days. Evaluate on an entirely held-out day without using its labels or scans during fitting. This tests a change of day instead of similarity within one survey session.

### D10. Energy and heartbeats · [X10](/misc/iot_review_guide.html#x10)

- **1 mark.** $6+4-1=9$ packets are sent. Sensing plus transmission costs $120(2)+9(8)=312$ mJ.
- **1 mark.** The periodic baseline costs $120(2+8)=1{,}200$ mJ. The saving is $(1{,}200-312)/1{,}200=74\%$. Both designs still pay for 120 measurements.

### D11. Two readings of a threshold rule · [X11](/misc/iot_review_guide.html#x11) · [8.8](/misc/iot_review_guide.html#s8-8)

- **1 mark.** With both limits inclusive, all four readings are sent: $25,28,31,28$ °C. This costs $4(2)+4(6)=32$ mJ per cycle, allowing $\lfloor500/32\rfloor=15$ complete cycles with 20 mJ left.
- **1 mark.** With a strict soft threshold, only the first 25 °C and the 31 °C report are sent. Each cycle costs $4(2)+2(6)=20$ mJ, allowing **25 complete cycles**. The strict rule misses changes of exactly 3 °C such as 25 to 28 °C, so fewer reports can also mean delayed or missed events.

## Diagnose your results

Record core and extension scores separately. A correct guess is a reason to retest the concept. Use the table to decide which mechanism to explain or recompute without the key.

| If you missed these items | Retest this skill |
|---|---|
| A1–A4, B1, B6 | Trace one observation from a physical object to a verified outcome. Explain where the energy and the information come from. |
| A5–A6, B2, C1 | Draw the sensor before and after movement. Convert every area and distance to SI units. |
| A7–A13, B3, C2–C5 | Draw a time axis. Mark byte ranges, missing data, separate loss epochs, connection setup and object transfers. |
| A14–A19, B4, C6 | Distinguish recovery, confidentiality, identity, integrity and freshness. Reconstruct the RSA example with the two moduli labelled. |
| A20–A21, B5, C7 | Label each number as a sample count, local parameter or update before averaging. |
| A22–A28, B7, C8 | Distinguish identity, proximity, geometry and learned representations. Work once with raw readings and once with graph neighbors. |
| A29–A32, B8, C9 | Write who starts each protocol, what gets forwarded and when the stored state changes. |
| D1–D11 | Revisit the matching X unit. Change one input and predict the direction of the result before calculating it. |

For each mistake, write the missing rule in one sentence. Then close the key and solve the item again. A useful final check is to explain why a tempting alternative would fail under the stated conditions.
