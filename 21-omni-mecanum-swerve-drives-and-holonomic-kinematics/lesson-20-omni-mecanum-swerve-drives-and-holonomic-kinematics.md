# Lesson 20: Holonomic Robotics (Omni-Wheel, Mecanum ও Swerve Drive) — সাধারণ গাড়ি পাশের দিকে যেতে না পারলেও ওয়্যারহাউস রোবট কীভাবে না ঘুরেই ডানে-বামে পিছলে চলে?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে **Non-Holonomic** বনাম **Holonomic** গতির পার্থক্য কী, কীভাবে ৪৫° কোণের রোলার বসানো **Mecanum চাকা** ৪টি ফোর্স ভেক্টর যোগ-বিয়োগ করে রোবটকে না ঘুরেই ডানে-বামে (`Strafe`) ও কোণাকুণি চালায় এবং `ESP`-এ তার `Inverse Kinematics` কোড কীভাবে কাজ করে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-10-Robotics-Mechanics-Control` |
| **Difficulty Tier** | `Level 1: Foundation -> Level 2: Mobile Robotics & Kinematics` |
| **আনুমানিক সময়** | `৪৫ মিনিট পড়া + ৪০ মিনিট Python সিমুলেশন ও ৳০ পরীক্ষা` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 02: রোবটের চাকা, গিয়ার ও সেন্সর](../02-sensors-robot-eyes/lesson-02-robot-wheels-gears-and-sensors.md), [Lesson 19: Cable-Driven Robots ও Continuum Arms](../20-cable-driven-robots-tendons-continuum-arms-and-bio-mechanics/lesson-19-cable-driven-robots-tendons-continuum-arms-and-capstan-drives.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-02-Thinking-Logic-Math`, `Part-07-PCB-and-Embedded`, `Part-17-CAD-and-Product-Design` |
| **Audio / Visual লিংক** | [Lesson 20 অডিও স্ক্রিপ্ট](lesson-20-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** সরু জায়গায় গাড়ি পার্ক করতে (Parallel Parking) গিয়ে ড্রাইভারকে বারবার সামনে-পেছনে ঘুরতে হয়, কারণ সাধারণ গাড়ি সরাসরি পাশের দিকে চলতে পারে না! অথচ ফ্যাক্টরি বা বড় ওয়্যারহাউসের রোবটগুলো একই জায়গায় দাঁড়িয়ে মুখ না ঘুরিয়েই কাঁকড়ার মতো হুট করে ডানে-বামে বা ৪৫° কোণে পিছলে চলে যায় কীভাবে?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকে ভাবেন এর জন্য চাকাগুলোকে আলাদা আলাদা স্টিয়ারিং মোটর দিয়ে ৯০° ঘুরাতে হয়। আসলে **Mecanum** বা **Omni-Wheel** রোবটে কোনো স্টিয়ারিং মেকানিজমই থাকে না! চাকাগুলোর গায়ে ৪৫° বা ৯০° কোণে বসানো ছোট ছোট ফ্রি-ঘূর্ণায়মান রোলার (Rollers) আর স্মার্ট ভেক্টর গণিত দিয়েই রোবট যেকোনো দিকে চলতে পারে।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো তুমি আর তোমার বন্ধু মিলে একটা টেবিল ঠেলছ। তোমরা দুজনেই যদি সামনে ঠেলো, টেবিল সামনে যাবে। কিন্তু তুমি যদি টেবিলটাকে সামনের ডান কোণে ঠেলো আর তোমার বন্ধু পেছনের ডান কোণে ঠেলো, তবে সামনে আর পেছনের ধাক্কা কাটাকাটি হয়ে যাবে—আর টেবিলটা সোজা **ডান দিকে** সরে যাবে! **Mecanum রোবটের** চারটি চাকা ঠিক এভাবেই ৪৫° কোণে ধাক্কা দেয়: সামনের ধাক্কা কাটাকাটি হয়ে গেলেই রোবট না ঘুরে সোজা পাশের দিকে চলে!
* **Mentor / Parent Read-Aloud Script:**
  > "সাধারণ গাড়ির চাকা শুধু সামনে আর পেছনে ঘুরতে পারে, তাই পাশে যেতে হলে তাকে ঘুরে নিতে হয়। কিন্তু মেকানাম চাকার গায়ে তেরছা করে ছোট ছোট রোলার লাগানো থাকে। চারটি চাকাকে সঠিক দিকে ঘোরালে সামনে-পেছনের ধাক্কা কাটাকাটি হয়ে যায়, আর রোবটটা জাদুর মতো কাঁকড়ার চালে ডানে-বামে চলতে শুরু করে।"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Non-Holonomic বনাম Holonomic):** সমতলে একটি রোবটের ৩টি স্বাধীন গতি (**3 Degrees of Freedom**) থাকে: সামনে-পেছনে ($v_x$), ডানে-বামে ($v_y$), এবং নিজের অক্ষে ঘোরা ($\omega_z$)। সাধারণ গাড়ি সরাসরি $v_y$ নিয়ন্ত্রণ করতে পারে না, তাই এটি **Non-Holonomic**। যে রোবট একই সাথে স্বাধীনভাবে $(v_x, v_y, \omega_z)$ তিনটাই নিয়ন্ত্রণ করতে পারে, তাকে বলে **Holonomic Robot**।
2. **মৌলিক নিয়ম ২ (Mecanum Inverse Kinematics):** চাকার ব্যাসার্ধ $r$ এবং রোবটের অর্ধ-দৈর্ঘ্য ও অর্ধ-প্রস্থের যোগফল $L = l_x + l_y$ হলে চারটি চাকার কৌণিক বেগ:
   $$\omega_{FL} = \frac{v_x - v_y - L\omega_z}{r}, \quad \omega_{FR} = \frac{v_x + v_y + L\omega_z}{r}$$
   $$\omega_{RL} = \frac{v_x + v_y - L\omega_z}{r}, \quad \omega_{RR} = \frac{v_x - v_y + L\omega_z}{r}$$
   খেয়াল করো: শুধু বামে যেতে ($v_y > 0, v_x=0, \omega_z=0$) `FL` ও `RR` উল্টো দিকে (`-10 rad/s`) আর `FR` ও `RL` সামনের দিকে (`+10 rad/s`) ঘুরবে!
3. **মৌলিক নিয়ম ৩ (চাকা বসানোর X-প্যাটার্ন শর্ত):** ওপর থেকে দেখলে চারটি Mecanum চাকার রোলারগুলো যেন অবশ্যই একটি **`X`** আকার তৈরি করে। উল্টো (`O`-প্যাটার্ন) করে বসালে রোবট কখনোই নিজের অক্ষে ঘুরতে বা ঠিকমতো Strafe করতে পারবে না!

```mermaid
flowchart LR
    A["Joystick / Planner (vx, vy, wz)"] --> B["ESP Inverse Kinematics Solver"]
    B --> C["4x Motor PID + PWM (FL, FR, RL, RR)"]
    C --> D["45° Mecanum Rollers (Force Vector Sum)"]
    D --> E["360° Holonomic Motion (Strafe / Diagonal / Spin)"]
```

## ৪. Deep Math, Science & Engineering Layer (Python সিমুলেশন ও ড্রাইভ তুলনা)

| ড্রাইভ সিস্টেম | মোটর সংখ্যা | Holonomic? | প্রধান সুবিধা ও সীমাবদ্ধতা |
| :--- | :--- | :--- | :--- |
| **Differential Drive** | ২টি | না | সবচেয়ে সস্তা ও মজবুত, কিন্তু সরাসরি পাশে যেতে পারে না |
| **3/4-Wheel Omni-Drive** | ৩ বা ৪টি | হ্যাঁ | হালকা রোবটে দারুণ মসৃণ, কিন্তু ভারী ওজন ও উঁচু-নিচু মেঝেতে দুর্বল |
| **Mecanum Drive** | ৪টি | হ্যাঁ | কমপ্যাক্ট আয়তাকার ফ্রেম; কিন্তু রোলার স্লিপের কারণে গ্রিপ ও দক্ষতা কম |
| **Swerve Drive** | ৮টি (৪ ড্রাইভ + ৪ স্টিয়ার) | হ্যাঁ | সর্বোচ্চ গতি, ট্র্যাকশন ও টর্ক (প্রতিটি চাকা ৩৬০° ঘোরে), কিন্তু জটিল ও ব্যয়বহুল |

* **কোড / Python সিমুলেশন (Runnable Python Simulation):**

```python
# Part 10 Lesson 20: Mecanum 4-Wheel Holonomic Inverse & Forward Kinematics
# Robot geometry: wheel radius r = 0.05 m, half-length lx = 0.15 m, half-width ly = 0.12 m
r = 0.05
L = 0.15 + 0.12  # lx + ly = 0.27 m

def inverse_kinematics(vx, vy, wz):
    """Return wheel angular speeds (rad/s): (w_fl, w_fr, w_rl, w_rr)"""
    w_fl = (vx - vy - L * wz) / r
    w_fr = (vx + vy + L * wz) / r
    w_rl = (vx + vy - L * wz) / r
    w_rr = (vx - vy + L * wz) / r
    return w_fl, w_fr, w_rl, w_rr

def forward_kinematics(w_fl, w_fr, w_rl, w_rr):
    """Reconstruct robot body velocity (vx, vy, wz) from wheel speeds"""
    vx = (r / 4.0) * (w_fl + w_fr + w_rl + w_rr)
    vy = (r / 4.0) * (-w_fl + w_fr + w_rl - w_rr)
    wz = (r / (4.0 * L)) * (-w_fl + w_fr - w_rl + w_rr)
    return vx, vy, wz

maneuvers = [
    ("Forward (0.5 m/s)",     0.5, 0.0, 0.0),
    ("Sideways Strafe Left",  0.0, 0.5, 0.0),
    ("45-deg Diagonal",       0.5, 0.5, 0.0),
    ("Pure Spin (2.0 rad/s)", 0.0, 0.0, 2.0),
]

print("=== Mecanum Holonomic Robot Kinematics (r=0.05m, lx+ly=0.27m) ===")
for name, vx, vy, wz in maneuvers:
    w_fl, w_fr, w_rl, w_rr = inverse_kinematics(vx, vy, wz)
    rvx, rvy, rwz = forward_kinematics(w_fl, w_fr, w_rl, w_rr)
    err = abs(vx - rvx) + abs(vy - rvy) + abs(wz - rwz)
    print(f"  {name:<22} | FL={w_fl:+6.2f} FR={w_fr:+6.2f} RL={w_rl:+6.2f} RR={w_rr:+6.2f} rad/s | Recon Err={err:.4f}")
```

* **যাচাইকৃত আউটপুট (Verified Output):**

```text
=== Mecanum Holonomic Robot Kinematics (r=0.05m, lx+ly=0.27m) ===
  Forward (0.5 m/s)      | FL=+10.00 FR=+10.00 RL=+10.00 RR=+10.00 rad/s | Recon Err=0.0000
  Sideways Strafe Left   | FL=-10.00 FR=+10.00 RL=+10.00 RR=-10.00 rad/s | Recon Err=0.0000
  45-deg Diagonal        | FL= +0.00 FR=+20.00 RL=+20.00 RR= +0.00 rad/s | Recon Err=0.0000
  Pure Spin (2.0 rad/s)  | FL=-10.80 FR=+10.80 RL=-10.80 RR=+10.80 rad/s | Recon Err=0.0000
```

* **Edge Cases ও সাধারণ ভুল:**
  1. **মোটরের গতি সমান না হওয়া (No Encoder/PID):** Mecanum রোবটে কোনো একটি মোটর সামান্য ধীর ঘুরলে ভেক্টর কাটাকাটি না হয়ে রোবট সোজা পাশে না গিয়ে বেঁকে যাবে! তাই প্রতিটি চাকায় `Encoder` ও `PID` স্পিড কন্ট্রোল রাখা জরুরি।
  2. **অসমান মেঝে ও স্লিপেজ:** Mecanum চাকার রোলারগুলো ছোট হওয়ায় কাঁচা মাটি বা নুড়ি-পাথরে এগুলো আটকে যায়। এটি শুধু মসৃণ ফ্লোর (ওয়্যারহাউস, ল্যাব, হাসপাতাল)-এর জন্য সেরা।

## ৫. Game Theory & World Lens (বাস্তব জীবনের কৌশল)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ওয়্যারহাউসে জায়গার দাম অনেক বেশি—সাধারণ ফর্কলিফট ঘোরানোর জন্য চওড়া গলি লাগে, কিন্তু Holonomic রোবট সরু গলিতেই ৩০–৪০% বেশি তাক (Rack) বসানোর সুযোগ করে দেয়। |
| **Dominant Strategy** | পরিবেশ বুঝে আর্কিটেকচার বাছা—মসৃণ ইনডোর ফ্লোরে **Mecanum**, হাই-স্পিড ভারী লোডে **Swerve**, আর আউটডোর মাঠে **Differential/Tracked Drive**। |
| **Red-Ocean / Exploitation Trap** | অতিরিক্ত স্বাধীনতা (**Degrees of Freedom**) নিলে সবসময় তার মূল্য চুকাতে হয়—Mecanum-এ ৩য় স্বাধীনতার বদলে ট্র্যাকশন ও পাওয়ার এফিশিয়েন্সি কমে যায়। |
| **Second-Order Effects** | `Inverse Kinematics` ব্যবহার করে মানুষ শুধু "কোন দিকে যেতে চাই" (`vx, vy, wz`) তা বলে দেয়, আর জটিল ৪-চাকার সমন্বয় `ESP` নিজেই মুহূর্তে করে ফেলে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

চারটি আলাদা চাকা যদি একই লক্ষ্যে (সঠিক গণিত মেনে) কাজ না করে, তবে তারা একে অপরকে টেনে ধরে রোবটকে অচল করে দেয়—আবার সঠিক সমন্বয়ে তারা অসাধ্য (পাশে চলা) সাধন করে। একটি পরিবার, টিম বা সমাজেও ভিন্ন ভিন্ন দক্ষতার মানুষ যখন অহংকার ছেড়ে অভিন্ন সৎ লক্ষ্যে সমন্বিতভাবে কাজ করে, তখনই বড় সাফল্য আসে।

## ৭. Ultra-Creativity & Cross-Domain Synthesis (ESP ও নতুন উদ্ভাবন)

* **ESP + ESP-NOW ৩৬০° মিনি ওয়্যারহাউস রোবট:** একটি `ESP`, ৪টি `N20` বা `TT` গিয়ার মোটর, ২টি `TB6612FNG` ড্রাইভার এবং ৪টি সস্তা Mecanum চাকা দিয়ে তুমি হাতের তালুর সমান Holonomic রোবট বানাতে পারো। উপরের ঠিক ৪ লাইনের `Inverse Kinematics` কোড `ESP`-এ আপলোড করে আরেকটি `ESP` জয়স্টিক থেকে `ESP-NOW` দিয়ে শূন্য-ল্যাটেন্সিতে ডানে-বামে চালানো সম্ভব!
* **ক্রস-ডোমেইন সংযোগ:** `Part-02`-এর ভেক্টর বিভাজন ও ম্যাট্রিক্স, `Part-07`-এর `ESP` PWM কন্ট্রোল এবং `Part-10`-এর Holonomic Kinematics একসাথে কাজ করছে।

## ৮. Build-from-Scratch Challenge (হাতে-কলমে চ্যালেঞ্জ ও ৳০ হোম এক্সপেরিমেন্ট)

* **৳০ হোম এক্সপেরিমেন্ট ("৪৫° পেন্সিল রোলার ভেক্টর ল্যাব"):**
  ১. টেবিলের ওপর ২টি গোল পেন্সিল বা কলম সমান্তরালে ৪৫° কোণে তেরছা করে রাখো।
  ২. তার ওপর একটি পাতলা নোটবুক রাখো এবং সোজা সামনের দিকে আলতো করে ধাক্কা দাও।
  ৩. লক্ষ্য করো তুমি সোজা ধাক্কা দেওয়া সত্ত্বেও নোটবুকটি পেন্সিলের গড়ানোর কারণে কোণাকুণি ৪৫° দিকে সরে যাচ্ছে! ঠিক এভাবেই Mecanum চাকার তেরছা রোলারগুলো সামনের ঘূর্ণনকে কোণাকুণি ফোর্সে রূপান্তরিত করে।
* **Feynman Test:** একজন বন্ধুকে ১ মিনিটে বোঝাও—"Mecanum রোবটে চারটি চাকাকে ৪৫° রোলার দিয়ে X-প্যাটার্নে বসাতে হয় কেন?"

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

১. **আমাদের Python সিমুলেশনে রোবটকে শুধু বাম দিকে (`vy = 0.5 m/s`, `vx = 0`, `wz = 0`) চালাতে চারটি চাকার বেগ কত হয়েছে?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
`FL = -10.00 rad/s`, `FR = +10.00 rad/s`, `RL = +10.00 rad/s`, এবং `RR = -10.00 rad/s` (আর `Forward Kinematics` পুনর্গঠন ত্রুটি `0.0000`)!
</details>

২. **একই সিমুলেশনে ৪৫° কোণাকুণি (`vx = 0.5`, `vy = 0.5`) চলার সময় কোন দুটি চাকা একদম স্থির (`0.00 rad/s`) ছিল?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
`FL` এবং `RR` চাকা দুটি `0.00 rad/s` (স্থির) ছিল, আর শুধু `FR` ও `RL` চাকা `+20.00 rad/s` বেগে ঘুরে রোবটকে ৪৫° কোণাকুণি নিয়ে গেছে!
</details>

৩. **উঁচু-নিচু কাঁচা রাস্তায় ভারী বোঝা টানার জন্য Mecanum চাকা কেন ভালো পছন্দ নয়?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
Mecanum চাকার ছোট ছোট ফ্রি রোলারগুলো অমসৃণ মাটি বা পাথরে আটকে যায় এবং প্রচুর স্লিপ করে—তাই আউটডোরে Differential বা Tracked Drive অনেক বেশি কার্যকর।
</details>

## ১০. Mastery Checklist ও Navigation

- [ ] আমি Holonomic ও Non-Holonomic রোবটের পার্থক্য বুঝেছি।
- [ ] আমি Python-এ Mecanum `Inverse` ও `Forward Kinematics` চালিয়ে ৪টি ম্যানুভার যাচাই করেছি।
- [ ] আমি Omni, Mecanum ও Swerve Drive-এর সুবিধা ও সীমাবদ্ধতা তুলনা করতে পারি।
- [ ] আমি ৳০ ৪৫° পেন্সিল রোলার পরীক্ষাটি করেছি।

| আগের অধ্যায় | মাস্টার সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 19: Cable-Driven Robots ও Continuum Arms](../20-cable-driven-robots-tendons-continuum-arms-and-bio-mechanics/lesson-19-cable-driven-robots-tendons-continuum-arms-and-capstan-drives.md) | [Part 10 README](../README.md) | আসছে (Lesson 21) |
