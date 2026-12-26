# Lesson 08: Finite State Machines (FSM), Behavior Trees ও Swarm Robotics

> **পার্ট:** Part 10 — Robotics, Mechanics & Control (Zero to Mastery)  
> **স্তর:** Zero Level থেকে Autonomous Systems Architecture  
> **পূর্বশর্ত:** [Lesson 07: Kalman Filter, Sensor Fusion ও Odometry](../08-sensor-fusion-and-kalman-filter/lesson-07-kalman-filter-sensor-fusion-and-robot-odometry.md)

---

## ১. হুক ও প্রচলিত ভুল ধারণা (Hook & Common Myth)

তুমি একটি স্বয়ংক্রিয় `ESP` রোবট বানালে যা ঘরে টহল দেবে, বাধা দেখলে ঘুরে যাবে, আর ব্যাটারি কমে গেলে চার্জারে ফিরবে। শুরুতে তুমি ২০টা `if-else` লিখে কোড করলে—কিন্তু দেখা গেল বাধা এড়াতে গিয়ে রোবট চার্জারের কথা ভুলে যাচ্ছে, আর ব্যাটারি লো হলে একই জায়গায় ঘুরপাক খাচ্ছে!

**প্রচলিত ভুল ধারণা (Common Myth):**  
*"রোবটকে বুদ্ধিমান করতে হলে শত শত `if-else` কন্ডিশন লিখতে হয়, আর ১০০টি রোবট একসাথে চালাতে হলে অবশ্যই বিশাল একটি কেন্দ্রীয় সুপারকম্পিউটার লাগবে।"*

**বাস্তবতা (Reality):**  
পেশাদার রোবটিকসে অগোছালো `if-else`-এর বদলে ব্যবহার হয় **Finite State Machines (FSM)** এবং **Behavior Trees**—যা রোবটের মস্তিষ্ককে একদম পরিষ্কার ও নিরাপদ রাখে। আর **Swarm Robotics** (যেমন শত শত ড্রোনের লাইট শো বা পিঁপড়ের দল) কোনো কেন্দ্রীয় বস ছাড়াই কেবল ৩–৪টি সহজ স্থানীয় নিয়ম মেনে সম্মিলিতভাবে বিস্ময়কর বুদ্ধিমত্তা (**Emergent Intelligence**) তৈরি করে!

---

## ২. একদম সহজ গল্প (ELI5 Story) ও পড়ে শোনানোর স্ক্রিপ্ট

### গল্প: ট্রাফিক লাইট আর পিঁপড়ের দল
একটি **ট্রাফিক লাইট** কখনো একসাথে লাল এবং সবুজ হয় না। এর নির্দিষ্ট মাত্র ৩টি অবস্থা (**States**) আছে: `RED`, `GREEN`, `YELLOW`। আর একটি নির্দিষ্ট ঘটনা (**Event / Timer**) ঘটলেই কেবল সে এক অবস্থা থেকে আরেক অবস্থায় যায় (`GREEN` $\rightarrow$ `YELLOW` $\rightarrow$ `RED`)। এটাই হলো **Finite State Machine (FSM)**!

এবার ভাবো একটি **পিঁপড়ের কলোনি**। ওদের কি কোনো সেনাপতি মাইক হাতে নিয়ে প্রতিটা পিঁপড়েকে বলে দেয় "তুমি ডানে যাও, তুমি বামে যাও"? না! প্রতিটি পিঁপড়ে কেবল ২টি ছোট নিয়ম মানে:
1. খাবার না পেলে এদিক-ওদিক খোঁজো।
2. খাবার পেলে ফেরার পথে মাটিতে সুগন্ধি (Pheromone) ছিটিয়ে যাও, আর অন্য পিঁপড়েরা সেই গন্ধের রাস্তা ধরে হাঁটো।

এই দুটি সামান্য নিয়ম মিলেই হাজার হাজার পিঁপড়ে মিলে খাবারের **সবচেয়ে ছোট রাস্তা** খুঁজে বের করে ফেলে! রোবটিকসে এই ধারণার নামই **Swarm Robotics**।

### পড়ে শোনানোর অংশ (Read-Aloud Script)
> একটি স্বয়ংক্রিয় রোবটকে একসাথে অনেকগুলো কাজ শেখাতে গেলে সাধারণ ইফ এলস কোড দ্রুত জটিল ও এলোমেলো হয়ে যায়। এর পেশাদার সমাধান হলো ফাইনাইট স্টেট মেশিন বা এফ এস এম। ঠিক ট্রাফিক লাইটের মতোই এখানে রোবটটি একটি নির্দিষ্ট মুহূর্তে কেবল একটি স্পষ্ট অবস্থায় থাকে, যেমন আইডল, টহল দেওয়া, বাধা এড়ানো কিংবা চার্জিং। আর নির্দিষ্ট কোনো সেন্সর সিগন্যাল পেলেই কেবল সে নিরাপদ নিয়ম মেনে এক অবস্থা থেকে আরেক অবস্থায় বদলে যায়। আরও জটিল রোবটের জন্য ব্যবহার করা হয় বিহেভিয়ার ট্রি, যেখানে সবচেয়ে জরুরি কাজ যেমন ব্যাটারি বা নিরাপত্তা সবার আগে অগ্রাধিকার পায়। অন্যদিকে সোয়ার্ম রোবটিকস আমাদের শেখায় কীভাবে কোনো কেন্দ্রীয় বস ছাড়াই শত শত ছোট রোবট বা ড্রোন পিঁপড়ে ও পাখির ঝাঁকের মতো মাত্র তিনটি সহজ নিয়ম মেনে একসাথে দারুণ কাজ করতে পারে। একটি রোবট নষ্ট হয়ে গেলেও পুরো দল কাজ চালিয়ে যেতে পারে।

---

## ৩. মূলনীতির বিশ্লেষণ (First Principles Breakdown)

একটি স্মার্ট `ESP` রোভারের পরিষ্কার **Finite State Machine (FSM)** ডায়াগ্রাম:

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> PATROL : "Start Command"
    PATROL --> AVOID_OBSTACLE : "Distance < 25cm"
    AVOID_OBSTACLE --> PATROL : "Path Clear"
    PATROL --> RETURN_HOME : "Battery < 20%"
    AVOID_OBSTACLE --> RETURN_HOME : "Battery < 15%"
    RETURN_HOME --> CHARGING : "Dock Connected"
    CHARGING --> IDLE : "Battery == 100%"
    PATROL --> EMERGENCY_STOP : "Tilt > 45 deg / Fault"
    EMERGENCY_STOP --> IDLE : "Manual Reset"
```

### FSM বনাম Behavior Tree বনাম Swarm
1. **Finite State Machine (FSM):** ছোট থেকে মাঝারি রোবটের জন্য সেরা। প্রতি মুহূর্তে ঠিক একটি `State` সক্রিয় থাকে—ফলে বাগ ধরা অত্যন্ত সহজ।
2. **Behavior Tree (BT):** যখন স্টেট ২০–৫০টি হয়ে যায় (যেমন NASA-র Mars Rover বা হিউম্যানয়েড রোবট), তখন FSM-এর তীর জটিল হয়ে পড়ে। Behavior Tree কাজগুলোকে গাছের শাখার মতো **Priority Selector** ও **Sequence** আকারে সাজায় (যেমন: সবার আগে Safety Check $\rightarrow$ তারপর Battery $\rightarrow$ তারপর Mission)।
3. **Swarm Robotics (Boids-এর ৩টি নিয়ম):** পাখির ঝাঁক বা ড্রোন সোয়ার্মের ৩টি মূল নিয়ম:
   - **Separation:** পাশের রোবটের সাথে ধাক্কা খেয়ো না।
   - **Alignment:** পাশের রোবটগুলোর গড় দিকে মুখ ঘোরাও।
   - **Cohesion:** দলের কেন্দ্রের কাছাকাছি থাকো।

---

## ৪. গভীর গণিত, বিজ্ঞান ও প্রকৌশল স্তর (Deep Math & Engineering Layer)

### ৪.১ তুলনামূলক টেবিল: রোবটের সিদ্ধান্তের আর্কিটেকচার

| আর্কিটেকচার | সেরা ব্যবহার | সুবিধা | সীমাবদ্ধতা |
| :--- | :--- | :--- | :--- |
| **FSM (`switch-case`)** | `ESP` রোভার, ড্রোন মোড (`ARMED/DISARMED/RTH`) | হালকা, দ্রুত, ডিবাগ করা সহজ | অনেক স্টেট হলে Transition জটিল হয় |
| **Behavior Tree** | আধুনিক ROS 2 রোবট, ভিডিও গেম AI | মডুলার, অগ্রাধিকার (Priority) নিয়ন্ত্রণ সহজ | শুরুতে ফ্রেমওয়ার্ক শিখতে হয় |
| **Swarm (Decentralized)** | কৃষি ড্রোন ঝাঁক, সার্চ অ্যান্ড রেসকিউ | **No Single Point of Failure** (১টা নষ্ট হলেও দল চলে) | প্রতিটি রোবটের স্থানীয় সেন্সিং ও যোগাযোগ নিখুঁত হতে হয় |

### ৪.২ পরিষ্কার `ESP` C++ FSM কোড টেমপ্লেট (Zero-Spaghetti)
```cpp
enum RobotState { IDLE, PATROL, AVOID_OBSTACLE, RETURN_HOME, EMERGENCY_STOP };
RobotState currentState = IDLE;

void updateRobotFSM(float distCm, float batteryPct, bool startPressed) {
  // সর্বোচ্চ অগ্রাধিকার: জরুরি ব্যাটারি সুরক্ষা
  if (batteryPct < 15.0 && currentState != IDLE) {
    currentState = RETURN_HOME;
  }

  switch (currentState) {
    case IDLE:
      stopMotors();
      if (startPressed && batteryPct > 30.0) currentState = PATROL;
      break;

    case PATROL:
      driveForward();
      if (distCm < 25.0) currentState = AVOID_OBSTACLE;
      break;

    case AVOID_OBSTACLE:
      turnRight();
      if (distCm > 40.0) currentState = PATROL;
      break;

    case RETURN_HOME:
      navigateToDock();
      break;

    case EMERGENCY_STOP:
      stopMotors();
      break;
  }
}
```
লক্ষ্য করো: `Avoid` শুরু হয় `25 cm`-এ, আর শেষ হয় `40 cm`-এ—এই মাঝখানের `15 cm` ফাঁককে বলে **Hysteresis**, যাতে রোবট বাধার কিনারায় দাঁড়িয়ে কাঁপতে (Chattering) না থাকে!

### ৪.৩ এজ কেস ও ব্যর্থতার ধরন (Edge Cases & Failure Modes)
- **Deadlock / Stuck State:** যদি `AVOID_OBSTACLE` অবস্থায় রোবট ঘুরতে গিয়ে কোণায় আটকে যায় এবং কখনোই `distCm > 40` না হয়, তবে রোবট সারাজীবন ঘুরতেই থাকবে। সমাধান: প্রতি স্টেটে একটি **Timeout** রাখো (যেমন ৫ সেকেন্ডে না ছাড়লে পেছনে যাও বা `EMERGENCY_STOP`)।
- **Missing Failsafe State:** কোনো অজানা সেন্সর এরর এলে রোবট যেন কখনোই অচল না হয়ে নিরাপদ `EMERGENCY_STOP` স্টেটে চলে যায়।

---

## ৫. গেম থিওরি ও বিশ্বদৃষ্টি (Game Theory & World Lens)

| পরিস্থিতি | খেলোয়াড় ও ইনসেনটিভ | গেম থিওরি ব্যাখ্যা | স্মার্ট প্রকৌশল সিদ্ধান্ত |
| :--- | :--- | :--- | :--- |
| **কেন্দ্রীয় সুপার-রোবট বনাম ১০টি ছোট Swarm রোবট** | একটি দামি রোবট নষ্ট হলে পুরো প্রজেক্ট বন্ধ; ১০টি ছোট রোবটে ১টি নষ্ট হলেও ৯০% কাজ চলে | **Resilience & Decentralization:** একক ব্যর্থতার বিন্দু (Single Point of Failure) দূর করা | বড় কৃষি জমি বা দুর্যোগ উদ্ধারে সস্তা, মডুলার একাধিক `ESP` ইউনিট ব্যবহার করা |

---

## ৬. নৈতিকতা ও ধার্মিকতা (Ethical & Moral Anchor)

কুরআনে মৌমাছি ও পিঁপড়ের সম্মিলিত শৃঙ্খলা ও সহযোগিতার (Swarm Intelligence) কথা বিস্ময়ের সাথে উল্লেখ করা হয়েছে। একটি একা রোবট বা একা মানুষের শক্তি সীমিত, কিন্তু সৎ উদ্দেশ্যে শৃঙ্খলাবদ্ধ দল (**জামাআত / Teamwork**) অসাধ্য সাধন করতে পারে। আর স্বয়ংক্রিয় রোবট বানানোর সময় অবশ্যই **Human-in-the-Loop Emergency Stop** রাখা নৈতিক দায়িত্ব—যেন মানুষের নিরাপত্তাই সর্বদা সর্বোচ্চ অগ্রাধিকার পায়।

---

## ৭. আল্ট্রা-ক্রিয়েটিভিটি ও ক্রস-ডোমেইন সংযোগ (Ultra-Creativity & Cross-Domain Synthesis)

- **নিজের দিনের রুটিন = FSM:** তুমি যদি পড়ার সময় (`DEEP_FOCUS` স্টেট) হঠাৎ নোটিফিকেশন দেখে ইউটিউবে ঢুকে পড়ো, তবে তোমার নিজের মস্তিষ্কে অপ্রয়োজনীয় State Transition ঘটছে! নিজের দিনের জন্য স্পষ্ট স্টেট (`FOCUS`, `FAMILY`, `REST`) ঠিক করলে উৎপাদনশীলতা দ্বিগুণ হয়ে যায়।

---

## ৮. শূন্য থেকে তৈরি করার চ্যালেঞ্জ (Build-from-Scratch Challenge)

### ৳০ হোম এক্সপেরিমেন্ট (কাগজে তোমার স্বপ্নের রোবটের FSM ডিজাইন)
1. একটি সাদা কাগজে তোমার পছন্দের একটি স্বয়ংক্রিয় যন্ত্র বেছে নাও—যেমন **"অটোমেটিক ছাদ-বাগান সেচ সিস্টেম"** বা **"স্মার্ট মুরগির খামার কন্ট্রোলার"**।
2. কাগজে ৪ থেকে ৫টি গোল বৃত্ত আঁকো (যেমন: `SLEEP`, `CHECK_SOIL`, `WATERING`, `TANK_EMPTY_ALERT`)।
3. তীর চিহ্ন দিয়ে লিখে দাও ঠিক কোন শর্তে (যেমন `Soil < 30%`, `Time > 10s`, `Water == LOW`) এক বৃত্ত থেকে অন্য বৃত্তে যাবে।
4. এবার একজন বন্ধুকে বলো তোমার আঁকা ছবিটা ভেঙে দেওয়ার চেষ্টা করতে (Edge Case খোঁজা)—যেমন "পাম্প চালু অবস্থায় পানির ট্যাংক খালি হয়ে গেলে কী হবে?"—তারপর সেই তীরটিও যোগ করো!

---

## ৯. নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. অগোছালো `if-else` কোডের তুলনায় **Finite State Machine (FSM)** ব্যবহারের প্রধান সুবিধা কী?
2. `AVOID_OBSTACLE` স্টেটে ঢোকার দূরত্ব `25 cm` আর বের হওয়ার দূরত্ব `40 cm` রাখা হয় কেন? এই কৌশলটির নাম কী?
3. **Swarm Robotics**-এ Boids-এর ৩টি স্থানীয় নিয়ম কী কী?
4. একটি কেন্দ্রীয় বড় রোবটের তুলনায় একাধিক ছোট Swarm রোবটের সবচেয়ে বড় সুবিধা কী?

---

## ১০. দক্ষতা যাচাই তালিকা (Mastery Checklist)

- [ ] আমি যেকোনো স্বয়ংক্রিয় রোবটের জন্য পরিষ্কার Finite State Machine (FSM) ডায়াগ্রাম আঁকতে পারি।
- [ ] আমি জানি কখন FSM, কখন Behavior Tree এবং কখন Swarm Robotics ব্যবহার করা হয়।
- [ ] আমি Hysteresis এবং State Timeout-এর মাধ্যমে রোবটের আটকে যাওয়া বা কাঁপা রোধ করতে পারি।
- [ ] আমি কাগজে আমার নিজের একটি প্রজেক্টের FSM এঁকে Edge Case যাচাই করেছি।

---

## নেভিগেশন (Navigation)

| পূর্ববর্তী লেসন | পার্ট ইনডেক্স | মাস্টার ইনডেক্স |
| :--- | :--- | :--- |
| [Lesson 07: Kalman Filter ও Sensor Fusion](../08-sensor-fusion-and-kalman-filter/lesson-07-kalman-filter-sensor-fusion-and-robot-odometry.md) | [Part 10 README](../README.md) | [Part 00 Master Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) |
