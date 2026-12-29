# Lesson 17: Teleoperation, Surgical Robotics (da Vinci), Motion Scaling ও Latency Compensation — হাজার মাইল দূর থেকে রোবট দিয়ে কীভাবে নিখুঁত অপারেশন বা বিপজ্জনক কাজ করা হয়?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে আপনি Master-Slave Teleoperation, মানুষের হাতের কাঁপুনি মুছে দেওয়ার Tremor Filtering ও Motion Scaling, এবং নেটওয়ার্কের দেরি (Latency) সত্ত্বেও রোবটকে স্থিতিশীল রাখার Smith Predictor ও Shared Autonomy কৌশল বুঝতে ও কোডে তৈরি করতে পারবেন।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-10-Robotics-Mechanics-Control` |
| **Difficulty Tier** | `Level 0: Kids → Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 01: PID Balance](../03-balance-and-pid/lesson-01-how-robots-work-and-pid-balance.md), [Lesson 13: Tactile Sensing ও Haptics](../14-tactile-sensing-haptics-and-dexterous-manipulation/lesson-13-tactile-sensing-haptics-and-dexterous-manipulation.md), [Lesson 14: Robot Functional Safety](../15-robot-safety-functional-safety-and-hardware-estops/lesson-14-robot-functional-safety-estops-and-fail-safe-control.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-06-Electronics-Fundamentals`, `Part-07-PCB-and-Embedded`, `Part-12-AI-and-Software` |
| **Audio / Visual লিংক** | [অডিও স্ক্রিপ্ট (Plain Text)](lesson-17-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** একজন দক্ষ সার্জন ঢাকার একটি রুমে বসে কন্ট্রোলার নাড়াচ্ছেন, আর কয়েকশ মাইল দূরে থাকা একটি রোবটের সূক্ষ্ম হাত একটি আঙুরের খোসা না ছিঁড়েই সেটি সেলাই করে দিচ্ছে! অথচ সাধারণ মানুষের হাত স্বাভাবিকভাবেই সেকেন্ডে ৮ থেকে ১২ বার সূক্ষ্মভাবে কাঁপে (Physiological Tremor)। কীভাবে একটি সার্জিক্যাল রোবট (যেমন da Vinci) মানুষের হাতের সেই কাঁপুনি সম্পূর্ণ মুছে ফেলে মানুষের চেয়েও ৫ গুণ বেশি নিখুঁতভাবে কাজ করে? আর যখন অপারেটর ও রোবটের মাঝখানে ইন্টারনেটের ৩০০ মিলিসেকেন্ড বা মঙ্গল গ্রহের ২০ মিনিটের দেরি (Latency) থাকে, তখন রোবট নিয়ন্ত্রণ হারিয়ে ভেঙে পড়ে না কেন?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই ভাবেন “সার্জিক্যাল রোবট মানে AI নিজে নিজে অপারেশন করে”, আর দূর থেকে রোবট চালানো মানে “ভিডিও গেমের জয়স্টিক ঘোরানোর মতো সোজা।” বাস্তবে আধুনিক সার্জিক্যাল রোবটের ৯৯% ক্ষেত্রেই চূড়ান্ত সিদ্ধান্ত ও নড়াচড়া করেন **মানুষ সার্জন (Leader-Follower Teleoperation)**, আর দূরত্ব ও নেটওয়ার্ক ল্যাটেন্সি সামান্য বাড়লেই সাধারণ জয়স্টিক কন্ট্রোলে মানুষ ও রোবট মিলে বিপজ্জনক **Pilot-Induced Oscillation** তৈরি করে বসে!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো তুমি খুব ছোট্ট একটা পিঁপড়ের ছবি আঁকতে চাও, কিন্তু তোমার হাত একটু একটু কাঁপছে। এখন যদি এমন একটা জাদুর পেন্সিল থাকে যেখানে তুমি হাত ৫ সেন্টিমিটার সরালে পেন্সিলের মাথা সরে মাত্র ১ সেন্টিমিটার, আর হাতের দ্রুত কাঁপুনিগুলো পেন্সিলটা পাত্তাই দেয় না—তাহলে তোমার আঁকা ছবিটা কতটা নিখুঁত হবে! এটাই হলো **Motion Scaling** এবং **Tremor Filtering**। আর ধরো তুমি চোখ বন্ধ করে আছ, আর তোমার বন্ধু ফোনে ২ সেকেন্ড দেরিতে বলছে “ডানে যাও, বামে যাও”—তখন তুমি বারবার দেয়ালে ধাক্কা খাবে! কিন্তু যদি তোমার পায়ে এমন একটা স্মার্ট জুতা থাকে যেটা নিজেই সামনে দেয়াল দেখলে থেমে যায়, তাহলে আর ধাক্কা লাগবে না। রোবটিক্সে মানুষ আর রোবটের এই যৌথ বুদ্ধিকে বলে **Shared Autonomy**।
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো আয়নায় দেখে দেখে কোনো ছবি আঁকার চেষ্টা করেছ? কিংবা তোমার বন্ধুকে ২ সেকেন্ড পরে পরে নির্দেশ দিয়ে কোনো বস্তু ছুঁতে বলেছ? দেখবে দেরি হলেই কাজটা কত কঠিন হয়ে যায়! রোবট ইঞ্জিনিয়াররা ঠিক এই দেরি সামলানোর জন্যই রোবটকে একটু নিজে ভাবার ক্ষমতা দেন।"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

দূরবর্তী রোবট নিয়ন্ত্রণ (Teleoperation)-কে নিরাপদ ও নিখুঁত করার চারটি মূল নিয়ম হলো:

1. **Leader–Follower Architecture ও Motion Scaling:**
   অপারেটর যে কন্ট্রোলার নাড়ান তাকে বলে **Leader (Master)**, আর আসল কাজ করা রোবটটিকে বলে **Follower (Slave)**। যদি Scaling Factor $k = 5$ হয়, তবে সার্জনের হাত $10\text{ mm}$ নড়লে রোবটের সূক্ষ্ম টুল নড়ে মাত্র $2\text{ mm}$। এতে নির্ভুলতা ৫ গুণ বেড়ে যায়।
2. **Tremor Filtering (Low-Pass Filter):**
   মানুষের সচেতন হাত নড়ার কম্পাঙ্ক সাধারণত **$0\text{–}3\text{ Hz}$**, কিন্তু হাতের অজান্তে কাঁপুনি (Tremor) ঘটে **$6\text{–}12\text{ Hz}$**-এ। একটি ডিজিটাল **Low-Pass Filter** (যেমন Cutoff $4\text{ Hz}$) মাঝখানে বসিয়ে দিলে সচেতন নড়াচড়া অক্ষুণ্ণ থাকে, আর কাঁপুনি সম্পূর্ণ ফিল্টার হয়ে মুছে যায়!
3. **Latency ও Phase Margin-এর বিপর্যয়:**
   ধরুন সিগন্যাল যেতে ও ভিডিও ফিরে আসতে মোট Round-Trip Latency $\tau = 400\text{ ms}$। অপারেটর যখন দেখেন রোবট এখনো লক্ষ্যে পৌঁছায়নি, তিনি জয়স্টিক আরও জোরে চাপেন—যদিও রোবট ততক্ষণে লক্ষ্য ছাড়িয়ে চলে গেছে! এই অতিরিক্ত সংশোধনই **Overshoot এবং Oscillation** ঘটায়।
4. **সমাধান: Predictive Display, Smith Predictor ও Shared Autonomy:**
   - **Predictive Display / Smith Predictor:** স্ক্রিনে বাস্তব লেট ভিডিওর ওপর রোবটের একটি রিয়েল-টাইম 3D “Ghost Model” দেখানো হয় যা কোনো দেরি ছাড়াই অপারেটরের কমান্ডে নড়ে।
   - **Shared Autonomy (Supervisory Control):** অপারেটর কেবল উচ্চ-স্তরের লক্ষ্য দেন (যেমন “ওই ভালভটা ধরো”), আর রোবটের স্থানীয় কম্পিউটার (`ESP` বা অনবোর্ড কন্ট্রোলার) মিলিসেকেন্ডের মধ্যে সংঘর্ষ এড়ানো, ফোর্স লিমিটিং ও গ্রিপ ব্যাল্যান্সিং সামলায়। মঙ্গল গ্রহের রোভারগুলো ঠিক এভাবেই চলে!

```mermaid
flowchart LR
    A["Human Operator (Leader Console)"] --> B["Tremor Filter (Low-Pass < 4 Hz) + Motion Scaling (1:5)"]
    B --> C["Communication Link (Delay / Latency τ)"]
    C --> D["Local Shared Autonomy & Safety Shield (Virtual Fixtures)"]
    D --> E["Follower Robot (Surgical / Space / Bomb-Disposal)"]
    E --> F["Force + Vision Feedback (Delay τ)"]
    F --> G["Predictive Ghost Display & Haptic Feedback"]
    G --> A
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **১. First-Order Low-Pass Tremor Filter + Motion Scaling:**
  সময় ধাপ $\Delta t$ এবং Cutoff Frequency $f_c$ হলে ফিল্টার সহগ $\alpha$:
  $$\alpha = \frac{2\pi f_c \Delta t}{1 + 2\pi f_c \Delta t}$$
  $$x_{\text{robot}}[n] = \frac{1}{k} \left( \alpha \cdot x_{\text{human}}[n] + (1 - \alpha) \cdot x_{\text{filtered}}[n-1] \right)$$
  এখানে $k$ হলো Motion Scaling অনুপাত (যেমন $k=5$)।

* **২. Time-Delay-এর কারণে Phase Lag (অস্থিতিশীলতার গণিত):**
  কন্ট্রোল লুপে $\tau$ সেকেন্ডের বিশুদ্ধ সময়-বিলম্ব (Pure Time Delay) সিস্টেমের ট্রান্সফার ফাংশনে $e^{-s\tau}$ গুণ করে, যা কোনো Gain না বাড়িয়েই ফ্রিকোয়েন্সি $\omega$-তে অতিরিক্ত ফেজ ল্যাগ তৈরি করে:
  $$\Delta \phi = -\omega \tau \text{ (radians)}$$
  যখন মোট ফেজ ল্যাগ $-180^\circ$ ($-\pi$ radians) স্পর্শ করে এবং লুপ গেইন $\ge 1$ হয়, তখন সিস্টেম অনিয়ন্ত্রিতভাবে কাঁপতে (Unstable Oscillation) শুরু করে! এ কারণেই **Bilateral Haptic Teleoperation** (যেখানে ফোর্স ফিডব্যাকও নেটওয়ার্কে ফেরে) মাত্র ৫০–১০০ ms ল্যাটেন্সিতেই অস্থিতিশীল হয়ে যেতে পারে—যা ঠেকাতে ইঞ্জিনিয়াররা **Wave Variables / Passivity-Based Control** ব্যবহার করেন।

* **৩. Teleoperation বনাম Autonomy স্তরের তুলনামূলক টেবিল:**

| কন্ট্রোল মোড | মানুষের ভূমিকা | রোবটের ভূমিকা | সর্বোচ্চ সহনীয় Latency | বাস্তব উদাহরণ |
| :--- | :--- | :--- | :--- | :--- |
| **Direct Teleoperation** | প্রতিটি জয়েন্ট/গতি সরাসরি চালানো | কেবল কমান্ড অনুকরণ করা | $< 100\text{ ms}$ | স্থানীয় da Vinci সার্জারি, FPV ড্রোন |
| **Bilateral Haptic Teleop** | গতি দেওয়া + স্পর্শ/চাপ অনুভব করা | ফোর্স সেন্সর ফেরত পাঠানো | $< 30\text{–}50\text{ ms}$ (নইলে কাঁপে) | সূক্ষ্ম মাইক্রো-অ্যাসেম্বলি, নিউক্লিয়ার হ্যান্ডলিং |
| **Shared Autonomy (Virtual Fixtures)** | দিকনির্দেশনা দেওয়া | দেয়াল/ধমনি এড়িয়ে চলা (No-Go Zone) | $100\text{ ms} \text{–} 2\text{ s}$ | আধুনিক সার্জিক্যাল অ্যাসিস্ট, ডিপ-সি ROV |
| **Supervisory Control** | শুধু লক্ষ্য (Waypoint/Task) ঠিক করা | নিজে পথ খুঁজে কাজ সম্পন্ন করা | কয়েক সেকেন্ড থেকে ২০+ মিনিট | NASA Perseverance Mars Rover |

* **Python সিমুলেশন (মানুষের হাতের ১০ Hz কাঁপুনি দূর করা — Tremor Filter + 1:5 Motion Scaling):**

```python
import math

def simulate_surgical_teleop(duration_s=2.0, fs=200, fc=3.5, scale_k=5.0):
    dt = 1.0 / fs
    alpha = (2.0 * math.pi * fc * dt) / (1.0 + 2.0 * math.pi * fc * dt)
    
    y_filt = 0.0
    max_human_err = 0.0
    max_robot_err = 0.0
    
    for i in range(int(duration_s * fs)):
        t = i * dt
        # সার্জনের আসল লক্ষ্য: 0.5 Hz মসৃণ নড়াচড়া (20 mm)
        true_intent = 20.0 * math.sin(2.0 * math.pi * 0.5 * t)
        # হাতের অজান্তে কাঁপুনি: 10 Hz, ±1.5 mm
        tremor = 1.5 * math.sin(2.0 * math.pi * 10.0 * t)
        human_hand = true_intent + tremor
        
        # Low-Pass Filter + Motion Scaling
        y_filt = alpha * human_hand + (1.0 - alpha) * y_filt
        robot_tip = y_filt / scale_k
        ideal_tip = true_intent / scale_k
        
        if t > 0.3:  # স্টার্টআপ ট্রানজিয়েন্ট বাদ দিয়ে ত্রুটি মাপা
            max_human_err = max(max_human_err, abs(human_hand - true_intent))
            max_robot_err = max(max_robot_err, abs(robot_tip - ideal_tip))
            
    print(f"মানুষের হাতের সর্বোচ্চ কাঁপুনি ত্রুটি : {max_human_err:.3f} mm")
    print(f"ফিল্টার + 1:{int(scale_k)} স্কেলিংয়ের পর রোবটের ত্রুটি : {max_robot_err:.3f} mm")
    print(f"নির্ভুলতা উন্নতি (Improvement Factor): {max_human_err / max_robot_err:.1f} গুণ!")

simulate_surgical_teleop()
```

* **Edge Cases ও Failure Modes (বাস্তবে কোথায় বিপদ ঘটে?):**
  1. **Packet Drop ও Watchdog Freeze:** অপারেশনের মাঝপথে ইন্টারনেট ৫০০ মিলিসেকেন্ড কেটে গেলে রোবট যদি শেষ কমান্ড ধরে চলতেই থাকে, তবে ভয়ংকর দুর্ঘটনা ঘটবে! সমাধান: প্রতিটি কমান্ডে **Heartbeat Counter** থাকে—১০০ ms নতুন প্যাকেট না এলে রোবট সাথে সাথে **Zero-Velocity Safe Brake** লক করে দেয়।
  2. **Lack of Haptic Feedback (চাপ না বোঝা):** অনেক সার্জিক্যাল রোবটে সার্জন শুধু 3D ক্যামেরা দেখেন, কিন্তু সুতা কত জোরে টানছেন তা হাতে অনুভব করতে পারেন না—ফলে নতুন সার্জনরা শুরুতে সুতা ছিঁড়ে ফেলেন। আধুনিক রোবটে তাই **Force-Sensing Instruments** ও **Virtual Fixtures** (বিপজ্জনক ধমনির চারপাশে অদৃশ্য দেয়াল) যোগ করা হচ্ছে।
  3. **Operator Cognitive Overload:** ক্যামেরার অ্যাঙ্গেল উল্টো থাকলে বা একাধিক রোবট একসাথে চালাতে গেলে অপারেটরের মস্তিষ্ক বিভ্রান্ত হয় (Spatial Disorientation)।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | রোগী ও গ্রামাঞ্চলের হাসপাতাল (বিশ্বমানের সার্জন চায়), বিশেষজ্ঞ সার্জন (সময় ও ভ্রমণ বাঁচাতে চায়), রোবট কোম্পানি (উচ্চ-মূল্যের হার্ডওয়্যার ও সাবস্ক্রিপশন বিক্রি করে)। |
| **Dominant Strategy** | পুরোপুরি অটোনোমাস AI রোবটের জন্য অপেক্ষা না করে **Human-in-the-Loop Shared Autonomy** তৈরি করা—এতে মানুষের বিচারবুদ্ধি ও রোবটের অতিমানবীয় স্থিরতা একসাথে পাওয়া যায় এবং একই সাথে ভবিষ্যতের Robot Learning-এর জন্য নিখুঁত ডেটাও সংগৃহীত হয়! |
| **Red-Ocean / Exploitation Trap** | “AI অটোনোমাস রোবট” বলে প্রচার করা অনেক ডেলিভারি বা হিউম্যানয়েড রোবট আসলে পেছন থেকে সস্তা শ্রমের দূরবর্তী অপারেটররা (Hidden Teleoperators) গোপনে চালায়! একে টেক দুনিয়ায় **Mechanical Turk Illusion** বলে। |
| **Second-Order Effects** | কম-ল্যাটেন্সি 5G/ফাইবার এবং Teleoperation-এর ফলে ভবিষ্যতে বাংলাদেশের যেকোনো গ্রামের দক্ষ অপারেটর ঘরে বসেই জাপান বা ইউরোপের ওয়্যারহাউস বা ফ্যাক্টরির রোবট চালিয়ে বৈদেশিক মুদ্রা আয় করতে পারবেন (**Remote Physical Labor**)। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** প্রযুক্তি মানুষের বিকল্প নয়, বরং মানুষের সীমাবদ্ধতা (যেমন হাতের কাঁপুনি বা ভৌগোলিক দূরত্ব) কাটিয়ে মানুষের সেবা করার একটি মাধ্যম। একটি জীবন বাঁচানো মানে পুরো মানবজাতিকে বাঁচানোর সমান—সার্জিক্যাল ও রেসকিউ রোবটিক্স সেই মহান উদ্দেশ্যেই নিবেদিত হওয়া উচিত।
* **নৈতিক সীমারেখা (Red Lines):** দূরবর্তী রোবট (Teleoperation) যখন যুদ্ধাস্ত্র বা নজরদারির কাজে ব্যবহৃত হয়, তখন অপারেটর এবং ক্ষতির মাঝে দূরত্ব তৈরি হওয়ায় মানুষের মধ্যে **Moral Detachment (সংবেদনশীলতা হারানো)** ঘটতে পারে। এছাড়া মেডিকেল বা হাই-রিস্ক টেলিঅপারেশনে স্পষ্ট **Accountability (দায়বদ্ধতা)** ও সাইবার-সিকিউরিটি (এনক্রিপ্টেড লিংক) ছাড়া কখনোই সিস্টেম চালু করা উচিত নয়।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যদি কোনো দূরবর্তী কন্ট্রোল সিস্টেম বানাই, তবে নেটওয়ার্ক বিচ্ছিন্ন হলে বা হ্যাকিংয়ের চেষ্টা হলে সিস্টেমটি যেন কোনো মানুষের ক্ষতি না করে নিজেই নিরাপদে থেমে যায়—সেই Fail-Safe ব্যবস্থা কি আমি সবার আগে রেখেছি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:**
  - **Teleoperation ↔ Imitation Learning (Part 10 Lesson 12):** আজ Tesla Optimus বা Figure-এর মতো হিউম্যানয়েড রোবটকে শেখানোর সবচেয়ে বড় উৎস হলো **VR Teleoperation**! মানুষ দূর থেকে রোবট চালিয়ে হাজার বার কাজটি করে দেখায়, আর রোবটের নিউরাল নেটওয়ার্ক সেই ডেটা দেখে নিজেই স্বয়ংসম্পূর্ণ হয়ে ওঠে।
  - **Low-Pass Tremor Filter ↔ Audio Electronics (Part 06 Lesson 17):** অডিও ইলেকট্রনিক্সে যেমন Low-Pass Filter উচ্চ-ফ্রিকোয়েন্সির হিস-হিস নয়েজ বাদ দিয়ে মিষ্টি বেস সাউন্ড রাখে, সার্জিক্যাল রোবটে ঠিক সেই একই গণিত মানুষের হাতের ১০ Hz কাঁপুনি বাদ দিয়ে মসৃণ নড়াচড়া রাখে!
* **"What If?" চ্যালেঞ্জ:** ধরুন বাংলাদেশের বড় বড় বৈদ্যুতিক ট্রান্সফরমার মেরামত বা গভীর ম্যানহোল পরিষ্কারের মতো প্রাণঘাতী কাজগুলোতে মানুষ নামার বদলে একটি সস্তা `ESP`-ভিত্তিক ৪-চাকা ও ২-বাহুবিশিষ্ট Teleoperated Robot ব্যবহার করা হলো, যেখানে অপারেটর নিরাপদ দূরত্বে বসে ফোনের স্ক্রিনে দেখে কাজ করবেন। মাত্র ২০,০০০ টাকার মধ্যে এরকম একটি Fail-Safe রোবটের মূল ৫টি সেন্সর ও সেফটি লজিক কী কী হবে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও `Feynman Test`):**
   - **২-সেকেন্ড ল্যাটেন্সি ড্রয়িং টেস্ট (৳০):** একজন বন্ধুকে কাগজ-কলম দিয়ে চোখ বন্ধ করে বসতে বলুন (তিনি হলেন Follower Robot), আর আপনি হলেন Leader। কাগজে একটি ছোট্ট গোল বৃত্তের ভেতর কলমের মাথা নিয়ে যাওয়ার নির্দেশ দিন—কিন্তু শর্ত হলো, বন্ধু যা করবে তা দেখে আপনি **ঠিক ২ সেকেন্ড গুনে তবেই** পরের নির্দেশ (“ডানে”, “বামে”, “থামো”) দেবেন! প্রথম চেষ্টায় দেখবেন কলম বারবার লক্ষ্য ছাড়িয়ে এদিক-ওদিক যাচ্ছে (Latency Oscillation)। দ্বিতীয় চেষ্টায় **Move-and-Wait** (অল্প সরিয়ে ২ সেকেন্ড থেমে দেখা) পদ্ধতি ব্যবহার করুন—দেখবেন কাজটি নিখুঁত হচ্ছে! এরপর বন্ধুকে ব্যাখ্যা করুন কেন মঙ্গল গ্রহের রোভারকে সরাসরি জয়স্টিকে চালানো যায় না (`Feynman Test`)।
2. **Level 2–3 (Builder / Engineer):**
   - উপরের Python সিমুলেশনটিতে একটি **৩০০ ms Time Delay** এবং একটি সরল Proportional Controller যোগ করে দেখুন কীভাবে ল্যাটেন্সি বাড়লেই রোবট কাঁপতে শুরু করে। এরপর একটি `ESP` বোর্ডে পটেনশিওমিটার (Leader) দিয়ে একটি সার্ভো মোটর (Follower) চালানোর কোড লিখুন যাতে **Low-Pass Tremor Filter**, **1:3 Motion Scaling**, এবং **Watchdog Timeout (১ সেকেন্ড ইনপুট না এলে সার্ভো হোল্ড)** যুক্ত থাকে।
3. **PhD+ (Research & Invention):**
   - Bilateral Teleoperation-এ যোগাযোগের বিলম্ব $\tau$ থাকলে কীভাবে **Wave Variables** ($u = \frac{b\dot{x} + F}{\sqrt{2b}}$) ব্যবহার করে সিস্টেমের Passivity ও স্থিতিশীলতা যেকোনো ধ্রুবক ল্যাটেন্সির জন্য গাণিতিকভাবে নিশ্চিত করা হয়, তা বিশ্লেষণ করুন এবং Virtual Fixtures-এর সাথে এর সমন্বয় ডিজাইন করুন।

## ৯. Self-Check Questions (নিজেকে যাচাই করুন)

1. **প্রশ্ন ১:** সার্জিক্যাল রোবট কীভাবে মানুষের হাতের স্বাভাবিক কাঁপুনি (Tremor) দূর করে?
   <details><summary>উত্তর দেখুন</summary>মানুষের সচেতন হাত নড়ার কম্পাঙ্ক ০–৩ Hz, আর অজান্তে কাঁপুনি হয় ৬–১২ Hz-এ। মাঝখানে ৩.৫–৪ Hz Cutoff-এর একটি Low-Pass Filter এবং Motion Scaling (যেমন ১:৫) বসিয়ে দিলে কাঁপুনি সম্পূর্ণ ফিল্টার হয়ে যায়।</details>
2. **প্রশ্ন ২:** নেটওয়ার্ক ল্যাটেন্সি (Latency) বাড়লে সাধারণ Teleoperation সিস্টেম কেন অস্থিতিশীল হয়ে কাঁপতে শুরু করে?
   <details><summary>উত্তর দেখুন</summary>সময় বিলম্ব $\tau$ সিস্টেমে $\Delta\phi = -\omega\tau$ অতিরিক্ত ফেজ ল্যাগ যোগ করে। ফলে অপারেটর পুরোনো তথ্য দেখে বারবার অতিরিক্ত সংশোধন (Over-correction) করেন, যা Pilot-Induced Oscillation বা অস্থিতিশীলতা তৈরি করে।</details>
3. **প্রশ্ন ৩:** Teleoperation-এ হঠাৎ নেটওয়ার্ক বিচ্ছিন্ন হলে রোবটের সবচেয়ে নিরাপদ আচরণ (Fail-Safe) কী হওয়া উচিত?
   <details><summary>উত্তর দেখুন</summary>Heartbeat/Watchdog টাইমার মেয়াদোত্তীর্ণ হলে (যেমন ১০০–২০০ ms প্যাকেট না এলে) রোবট শেষ কমান্ড চালিয়ে না গিয়ে সাথে সাথে Zero-Velocity Safe Brake বা Safe Hold মোডে লক হয়ে যাবে।</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (২-সেকেন্ড দেরির উদাহরণ দিয়ে Latency ও Shared Autonomy বোঝাতে পারি)।
- [ ] Motion Scaling, Low-Pass Tremor Filtering এবং Phase Lag-এর গণিত বুঝেছি।
- [ ] Direct Teleop, Bilateral Haptics, Shared Autonomy ও Supervisory Control-এর পার্থক্য জানি।
- [ ] **৳০ ল্যাটেন্সি ড্রয়িং এক্সপেরিমেন্ট** বা Python সিমুলেশন সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 16: Quadruped, ZMP ও Dynamic Locomotion](../17-quadruped-legged-robots-zero-moment-point-and-terrain-adaptation/lesson-16-quadruped-legged-robots-zmp-and-dynamic-locomotion.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 18 (আসছে...)` |
