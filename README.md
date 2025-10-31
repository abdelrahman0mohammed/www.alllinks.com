<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mashreq Useful Links</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&family=Great+Vibes&display=swap" rel="stylesheet">


  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <style>
    /* Reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: url('background.png') no-repeat center center fixed;
      background-size: cover;
      color: #fff;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      overflow-x: hidden;
      position: relative;
    }

    /* Bright overlay for contrast */
    body::before {
      content: "";
      position: absolute;
      top: 0; left: 0; right: 0; bottom: 0;
      background: rgba(0, 0, 0, 0.5);
      backdrop-filter: brightness(1.2) blur(2px);
      z-index: 0;
    }

    header {
      position: relative;
      z-index: 2;
      text-align: center;
      margin-top: 4rem;
      animation: fadeDown 1.5s ease forwards;
    }

    h1 {
      font-family: 'Great Vibes', cursive;
      color: #ff8c32;
      font-size: 3rem;
      text-shadow: 0 0 20px rgba(255, 140, 50, 0.8);
    }

    main {
      position: relative;
      z-index: 2;
      width: 90%;
      max-width: 1200px;
      margin-top: 3rem;
      display: flex;
      flex-direction: column;
      gap: 3rem;
      align-items: center;
      padding-bottom: 5rem;
    }

    .links-row {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1.5rem;
      width: 100%;
      justify-items: center;
    }

    .link-card {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 14px 22px;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 14px;
      text-decoration: none;
      color: #fff;
      font-weight: 500;
      letter-spacing: 0.4px;
      transition: all 0.3s ease;
      backdrop-filter: blur(6px);
      position: relative;
      overflow: hidden;
    }

    .link-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 0 25px rgba(255, 140, 50, 0.4);
      background: rgba(255, 140, 50, 0.12);
    }

    .link-card svg {
      width: 22px;
      height: 22px;
      color: #ff8c32;
      transition: all 0.3s ease;
    }

    .link-card:hover svg {
      color: #ffa94d;
      transform: scale(1.2);
    }

    @keyframes fadeDown {
      from {
        opacity: 0;
        transform: translateY(-30px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    footer {
      position: relative;
      z-index: 2;
      text-align: center;
      color: #bbb;
      padding: 1.5rem;
      font-size: 0.9rem;
    }

  </style>
</head>
<body>
  <header>
    <h1>Rise Every Day</h1>
  </header>

  <main>

    <!-- Row 1 -->
    <div class="links-row">
      <a href="https://hcld.fa.em2.oraclecloud.com/fscmUI/redwood/learner?tab=explore&pagesUseSessionStoredFilters=learning-landing" class="link-card" target="_blank">
        <i data-lucide="book-open"></i> Learning Portal
      </a>
      <a href="https://www.mashreq.com/en/uae/neo/" class="link-card" target="_blank">
        <i data-lucide="layout-dashboard"></i> Mashreq Neo
      </a>
      <a href="https://www.mashreqalislami.com/en/uae/neo/" class="link-card" target="_blank">
        <i data-lucide="moon"></i> Mashreq Islami
      </a>
      <a href="https://crm.mashreqbank.com" class="link-card" target="_blank">
        <i data-lucide="users"></i> CRM UAE
      </a>
      <a href="http://172.24.124.160/agentdesktop/" class="link-card" target="_blank">
        <i data-lucide="phone"></i> Avaya
      </a>
    </div>

    <!-- Row 2 -->
    <div class="links-row">
      <a href="http://dex1ozplapvmsrv:48080/SherlockConsoleInstance/sherlock-console/non-session/login" class="link-card" target="_blank">
        <i data-lucide="search"></i> Sherlock
      </a>
      <a href="https://microservices-npss-prod.mashreqbank.com/frontend#/login" class="link-card" target="_blank">
        <i data-lucide="activity"></i> NPSS
      </a>
      <a href="https://digital.mashreq.com/faceapp/" class="link-card" target="_blank">
        <i data-lucide="smile"></i> Face App
      </a>
      <a href="https://tbms.mashreqbank.com/tbms/login.do" class="link-card" target="_blank">
        <i data-lucide="sun"></i> Sunteck
      </a>
      <a href="https://aeflexcore/FCJNeoWeb" class="link-card" target="_blank">
        <i data-lucide="layers"></i> FLEXCUBE UAE
      </a>
    </div>

    <!-- Row 3 -->
    <div class="links-row">
      <a href="https://avayawfoprod.mashreq.com/wfo/control/signin" class="link-card" target="_blank">
        <i data-lucide="clock"></i> WFM
      </a>
      <a href="https://pymttracker.mashreqbank.com:8443/semantify/login.jsp" class="link-card" target="_blank">
        <i data-lucide="credit-card"></i> Payment Tracker
      </a>
      <a href="https://rcms.mashreq.com/kyc/" class="link-card" target="_blank">
        <i data-lucide="user-check"></i> CAMUNDA KYC
      </a>
      <a href="https://rcms.mashreq.com/onboarding" class="link-card" target="_blank">
        <i data-lucide="user-plus"></i> CAMUNDA Account
      </a>
      <a href="https://digital-sam.mashreq.com/sam/login" class="link-card" target="_blank">
        <i data-lucide="cpu"></i> SAM
      </a>
    </div>

    <!-- Row 4 -->
    <div class="links-row">
      <a href="https://edmsibps.mashreqbank.com/omniapp/" class="link-card" target="_blank">
        <i data-lucide="file-text"></i> EDMS
      </a>
      <a href="https://istat-backoffice.prod.mashreq.com/Uniserve-WebV4/" class="link-card" target="_blank">
        <i data-lucide="file-chart-column"></i> I Statement
      </a>
      <a href="https://xelerate.mashreqbank.com:7002/xelerate/login/user" class="link-card" target="_blank">
        <i data-lucide="rocket"></i> Xelerate
      </a>
      <a href="https://globalprime.prod.mashreq.com/PRIME4/TSPrimeRoot/Default.aspx" class="link-card" target="_blank">
        <i data-lucide="star"></i> Prime
      </a>
      <a href="https://rcms.mashreq.com/ccplod/ccplod/searchapplication" class="link-card" target="_blank">
        <i data-lucide="folder-search"></i> RCMS
      </a>
    </div>

    <!-- Row 5 -->
    <div class="links-row">
      <a href="https://avayawfoprod.mashreq.com/wfo/control/signin" class="link-card" target="_blank">
        <i data-lucide="headphones"></i> WFO
      </a>
      <a href="https://mashriqi.mashreq.com/" class="link-card" target="_blank">
        <i data-lucide="globe"></i> Mashriqi
      </a>
      <a href="https://mashrequae.sharepoint.com/_layouts/15/sharepoint.aspx" class="link-card" target="_blank">
        <i data-lucide="share-2"></i> SharePoint
      </a>
    </div>

  </main>

  <footer>
    &copy; 2025 Mashreq
  </footer>

  <script>
    lucide.createIcons();
  </script>
</body>
</html>
