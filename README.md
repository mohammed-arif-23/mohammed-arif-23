# Mohammed Arif T

**Full-stack developer · B.Tech Information Technology, 2027**  
Salem, Tamil Nadu, India

I build software for teams that run events, hospitals, and colleges. My work spans the public-facing app and the operational tools people use after launch.

[Website](https://arif.zone.id/) · [LinkedIn](https://www.linkedin.com/in/mohammedarif2303/)

---

## Shipped work

| System | What I built |
| :--- | :--- |
| **Event registration platform** | Reusable Next.js platform that processed **2,000+ paid registrations across three events**. I built configurable forms and fees, server-side Razorpay signature verification, bib assignment, and automated emails. |
| **Hospital operations app** | A MERN progressive web app for **15+ marketing staff**, with customer records, follow-ups, alerts, and dashboards. It replaced a workflow spread across WhatsApp and Excel. |
| **College websites and results portal** | A PHP/MySQL CMS with REST APIs, three institutional websites, a mobile-friendly semester results portal, and symposium registration with coordinator access. [AVS Engineering College](https://avsenggcollege.ac.in/) |
| **Hash Prime** | Designed the landing page and deployed a Next.js and MongoDB app with TOTP two-factor authentication and admin workflows for verification and support. [Website](https://hashprime.in/) |

### Inside the registration platform

```mermaid
flowchart LR
    Form["Event registration form"] --> Checkout["Razorpay checkout"]
    Checkout --> Verify{"Server verifies payment signature"}
    Verify -->|Valid| Register["Confirm registration"]
    Register --> Bib["Assign unique bib"]
    Register --> Email["Send confirmation email"]
```

## Public code to explore

| Repository | What to look for |
| :--- | :--- |
| [Service Monitor](https://github.com/mohammed-arif-23/service-monitor) | An operations dashboard for reviewing usage, failures, and spend. |
| [V8 Digital Twin](https://github.com/mohammed-arif-23/digital-twin) | 3D vehicle visualization and live telemetry for a simulated V8-powered car. |
| [Zero-Waste Packaging Recommender](https://github.com/mohammed-arif-23/ai-zero-waste-management) | Rule-based packaging recommendations and cost estimates, backed by FastAPI and MongoDB. |
| [Handwritten Digit Recognition](https://github.com/mohammed-arif-23/multi-digit-handwritten-number-predictor) | A PyTorch CNN trained on MNIST, with Flask and OpenCV for processing images containing multiple digits. |
| [360° AVS Campus Tour](https://github.com/mohammed-arif-23/360-Pano-AVS) | A browser-based panoramic campus tour. |

**Stack** · TypeScript, React, Next.js, Node.js, Python, PHP, MongoDB, MySQL  
**Recognition** · First place in Web Development at KSR College of Technology and Code Debugging at Mahendra Institutions of Technology, 2024.
