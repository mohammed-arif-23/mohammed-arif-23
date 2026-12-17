<img src="./salem-dusk.svg" width="100%" alt="Mohammed Arif T · Full-stack developer in Salem, India" />

<p align="center">
  <a href="https://arif.zone.id/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/mohammedarif2303/"><strong>LinkedIn ↗</strong></a> &nbsp; · &nbsp;
  <a href="#selected-projects"><strong>Selected projects ↓</strong></a>
</p>

I build software for hospitals, colleges, and events in Salem. My favorite part is figuring out what happens after someone clicks **Submit**. Did the payment clear? Who needs to follow up? Can the runner find their bib number?

## In the field

**2,000+ paid registrations across three events**  
I built a reusable Next.js registration platform with configurable forms and fees. The server verifies each Razorpay signature before confirming the registration, assigning a unique bib, and sending an email.

<details>
<summary>See the registration flow</summary>

```mermaid
flowchart LR
    Form["Event registration form"] --> Checkout["Razorpay checkout"]
    Checkout --> Verify{"Server verifies payment signature"}
    Verify -->|Valid| Register["Confirm registration"]
    Register --> Bib["Assign unique bib"]
    Register --> Email["Send confirmation email"]
```

</details>

**15+ hospital marketing staff**  
I replaced a mix of WhatsApp messages and Excel sheets with a progressive web app. The team can log visits, track follow-ups, and see which customers need attention.

**Three college websites**  
I built a PHP and MySQL content management system for [AVS Engineering College](https://avsenggcollege.ac.in/), along with a mobile results portal and symposium registration tools.

## Selected projects

<table>
<tr>
<td width="50%" valign="top">

### [V8 Digital Twin ↗](https://github.com/mohammed-arif-23/digital-twin)

Drive a simulated V8 and watch the gauges and live analytics respond to throttle and gear changes.

<sub>Next.js &nbsp; / &nbsp; Three.js &nbsp; / &nbsp; Server-sent events</sub>

</td>
<td width="50%" valign="top">

### [AVS in 360° ↗](https://github.com/mohammed-arif-23/360-Pano-AVS)

Walk through campus by moving between panoramic photographs. [Explore the tour](https://360-pano-avs.vercel.app/)

<sub>JavaScript &nbsp; / &nbsp; Pannellum</sub>

</td>
</tr>
<tr>
<td valign="top">

### [Reading handwriting ↗](https://github.com/mohammed-arif-23/multi-digit-handwritten-number-predictor)

Separate handwritten digits in an image, classify each crop, and read the number from left to right.

<sub>PyTorch &nbsp; / &nbsp; OpenCV &nbsp; / &nbsp; Flask</sub>

</td>
<td valign="top">

### [Zero-waste packaging ↗](https://github.com/mohammed-arif-23/ai-zero-waste-management)

Compare packaging materials and estimated costs using product details and a set of selection rules.

<sub>React &nbsp; / &nbsp; FastAPI &nbsp; / &nbsp; MongoDB</sub>

</td>
</tr>
</table>

**[Hash Prime ↗](https://hashprime.in/)** · I designed the landing page and deployed the Next.js and MongoDB app with two-factor authentication and admin tools for verification and support.

---

**B.Tech in Information Technology** · AVS Engineering College · Class of 2027  
**First place** · Web Development at KSR College of Technology and Code Debugging at Mahendra Institutions of Technology, 2024.
