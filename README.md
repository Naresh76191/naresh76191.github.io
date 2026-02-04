<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Naresh Kumar | Offensive Security Portfolio</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
  <style>
    body {
      margin: 0;
      padding: 0;
      background: linear-gradient(180deg, #0d1117, #020409);
      color: #c9d1d9;
      font-family: "Courier New", monospace;
      line-height: 1.7;
    }

    .container {
      max-width: 960px;
      margin: auto;
      padding: 60px 20px;
    }

    h1 {
      color: #58a6ff;
      font-size: 42px;
      margin-bottom: 5px;
    }

    h2 {
      color: #58a6ff;
      margin-bottom: 12px;
    }

    .subtitle {
      color: #8b949e;
      margin-bottom: 45px;
      font-size: 15px;
    }

    .cursor::after {
      content: "_";
      animation: blink 1s infinite;
    }

    @keyframes blink {
      0%, 50%, 100% { opacity: 1; }
      25%, 75% { opacity: 0; }
    }

.card {
  background: #161b22;
  border-left: 4px solid #ff4d4d;
  padding: 28px;
  margin-bottom: 35px;
  border-radius: 6px;
  box-shadow: 0 0 12px rgba(255, 77, 77, 0.15);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 0 20px rgba(255, 77, 77, 0.35);
}


    .card:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 35px rgba(88,166,255,0.18);
    }

    ul {
      padding-left: 20px;
    }

    li {
      margin-bottom: 10px;
    }

    a {
      color: #58a6ff;
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    small {
      color: #8b949e;
    }

    footer {
      text-align: center;
      color: #6e7681;
      margin-top: 70px;
      font-size: 14px;
    }
    .danger {
  border-left: 4px solid #ff4d4d;
  box-shadow: 0 0 12px rgba(255, 77, 77, 0.2);
}

.danger:hover {
  box-shadow: 0 0 25px rgba(255, 77, 77, 0.45);
}
@keyframes dangerGlow {
  0% {
    box-shadow: 0 0 12px rgba(255, 77, 77, 0.15);
  }
  50% {
    box-shadow: 0 0 28px rgba(255, 77, 77, 0.45);
  }
  100% {
    box-shadow: 0 0 12px rgba(255, 77, 77, 0.15);
  }
}

.danger {
  border-left: 4px solid #ff4d4d;
  animation: dangerGlow 3.5s infinite ease-in-out;
}
.danger::after {
  content: "";
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(
    120deg,
    transparent,
    rgba(255, 77, 77, 0.15),
    transparent
  );
  animation: scanSweep 6s infinite;
}

@keyframes scanSweep {
  0% { left: -100%; }
  50% { left: 100%; }
  100% { left: 100%; }
}

.danger {
  position: relative;
  overflow: hidden;
}
.card i {
  color: #ff4d4d;
  margin-right: 10px;
}

.card p {
  display: flex;
  align-items: center;
  gap: 10px;
}



  </style>
</head>

<body>
  <div class="container">

    <!-- HEADER -->
    <h1 class="cursor">Naresh Kumar</h1>
    <p class="subtitle">
      Offensive Security | VAPT | Bug Bounty | Red Team
    </p>

    <!-- ABOUT -->
    <div class="card">
      <h2>About Me</h2>
      <p>
        I am an offensive security professional with hands-on experience
        in Vulnerability Assessment and Penetration Testing (VAPT),
        bug bounty hunting, and red team tradecraft.
      </p>
      <p>
        I break applications the way attackers do and report findings
        the way businesses understand.
      </p>
    </div>

    <!-- WHAT I BREAK -->
    <div class="card danger">
      <h2 class="threat-title">What I Break</h2>
      <ul>
        <li>
          <strong>Web Applications</strong> – IDOR, Broken Access Control,
          Mass Assignment, Business Logic Flaws
        </li>
        <li>
          <strong>Authentication & Authorization</strong> – 2FA Bypass,
          Password Reset Abuse, Session Management Flaws
        </li>
        <li>
          <strong>API Security</strong> – BOLA, Parameter Tampering,
          Rate Limit Bypass
        </li>
        <li>
          <strong>Active Directory</strong> – Kerberoasting,
          Privilege Escalation, Lateral Movement
        </li>
      </ul>

      <p>
        I perform manual security testing across a broad range of
        vulnerability classes and actively attempt exploitation for
        every finding.
      </p>

      <p>
        Depending on application logic, existing defenses, and
        environment constraints, vulnerabilities may result in full
        exploitation, partial impact, or controlled proof-of-concept.
      </p>

      <p>
        My focus is on realistic attack paths, exploitability,
        and business impact — not just theoretical issues.
      </p>
    </div>

    <!-- HOW I THINK -->
    <div class="card">
      <h2>How I Think</h2>
      <ul>
        <li>Understand business logic and user roles first</li>
        <li>Map trust boundaries and data flow</li>
        <li>Abuse workflows instead of relying only on scanners</li>
        <li>Chain low-severity issues into high-impact attacks</li>
        <li>Prioritize account takeover, escalation, and data exposure</li>
        <p>
    Engagements focused on identifying gaps in detection,
    monitoring, and response rather than one-off exploitation.
  </p>
      </ul>
    </div>

    <!-- HOW I REPORT -->
    <div class="card">
      <h2>How I Report</h2>
      <p>
        I deliver clear, reproducible, and impact-driven security reports
        aligned with real-world risk.
      </p>
      <ul>
        <li>Plain-language vulnerability summaries</li>
        <li>Step-by-step reproduction guidance</li>
        <li>Sanitized proof of concept</li>
        <li>Risk rating and business impact explanation</li>
        <li>Actionable remediation and fix validation</li>
      </ul>
    </div>

    <!-- EXPERIENCE -->
    <div class="card">
      <h2>Professional Experience</h2>
      <p>
        <strong>Associate Information Security Consultant</strong><br>
        Xiarch Solutions Pvt. Ltd. (Aug 2024 – Present)
      </p>
      <ul>
        <li>
          Conducted comprehensive VAPT across
          <strong>Web, Mobile, API, Desktop, and AEPS-based applications</strong>.
        </li>
        <li>
          Performed network penetration testing and configuration reviews
          to strengthen infrastructure security posture.
        </li>
        <li>
          Conducted <strong>onsite internal Red Team simulations</strong>
          within enterprise environments to identify security blind spots
          and weaknesses in detection and response.
        </li>
        <li>
  Assessed <strong>Active Directory security</strong> including
  privilege escalation paths, lateral movement opportunities,
  and misconfigurations.
</li>
        <li>
          Authored audit and remediation reports and collaborated with
          developers to validate fixes.
        </li>
        <li>
          Assessed Chrome extensions for security misconfigurations and
          privacy risks.
        </li>
        <li>
          Improved testing efficiency through automation scripts and
          structured workflows.
        </li>
        <li>
          Built and used custom scripts and automation to improve
         assessment efficiency, achieving approximately
         <strong>30–40% faster testing workflows</strong>.
        </li>
        
      </ul>
    </div>

    <!-- ASSESSMENT SCOPE -->
    <div class="card">
      <h2>Assessment Scope</h2>
      <ul>
        <li>Web Application Security Testing</li>
        <li>API Security Testing</li>
        <li>Mobile Application Security (Android)</li>
        <li>Network & Infrastructure Security</li>
        <li>Chrome Extension Security</li>
        <li>Red Team & Adversary Simulation</li>
      </ul>
    </div>

    <!-- CERTIFICATIONS -->
    <div class="card">
      <h2>Certifications</h2>
      <ul>
        <li>Certified Application Security Practitioner (CAP)</li>
        <li>Certified Red Team Analyst (CRTA)</li>
        <li>Certified Ethical Hacker (CEH)</li>
        <li>IT / Network Security Certifications</li>
      </ul>
      <p>
        Certifications complement my hands-on experience and do not
        replace real-world exploitation and reporting.
      </p>
    </div>

    <!-- ACHIEVEMENTS -->
    <div class="card">
      <h2>Achievements & Community</h2>
      <ul>
        <li>Recognized as a <strong>Cybersecurity Influencer</strong> by
      <strong>Security BSides Bengaluru</strong></li>
        <li>Certificate of Appreciation – BSides Bengaluru (Volunteer)</li>
        <li>Active contributor to the cybersecurity community</li>
        <p>
This recognition was awarded for consistent contributions,
active community engagement, and measurable impact in
cybersecurity initiatives.
</p>
      </ul>
    </div>

    <!-- CONTACT -->
    <div class="card">
  <h2>Contact</h2>

  <p>
    <i class="fa-brands fa-github"></i>
    <a href="https://github.com/naresh76191" target="_blank">
      github.com/naresh76191
    </a>
  </p>

  <p>
    <i class="fa-brands fa-linkedin"></i>
    <a href="https://www.linkedin.com/in/naresh-kumar-58236b194" target="_blank">
      linkedin.com/in/naresh-kumar
    </a>
  </p>

  <p>
    <i class="fa-solid fa-envelope"></i>
    <a href="mailto:nareshkumar76191@gmail.com">
      nareshkumar76191@gmail.com
    </a>
  </p>
</div>


    <footer>
      © 2026 Naresh Kumar — Offensive Security Portfolio
    </footer>

  </div>
</body>
</html>
