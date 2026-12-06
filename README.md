# ishr-indian-chapter-portal
ISHR – Indian Chapter Case Intake and Auto-Print Portal


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>ISHR – Indian Chapter | Case Intake & Auto-Print Portal</title>
<style>
  :root {
    --navy: #0f294a;
    --navy-dark: #091a30;
    --gold: #b45309;
    --border: #cbd5e1;
    --bg: #f1f5f9;
    --text: #0f172a;
  }
  * { box-sizing: border-box; font-family: 'Segoe UI', Arial, sans-serif; }
  body { margin: 0; padding: 20px; background: var(--bg); color: var(--text); }
  .container { max-width: 940px; margin: auto; background: #fff; border: 1px solid var(--border); border-radius: 6px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,0.06); }
  .header { background: var(--navy); color: #fff; padding: 18px 24px; border-bottom: 4px solid var(--gold); }
  .header h1 { margin: 0; font-size: 19px; letter-spacing: 0.3px; }
  .header p { margin: 4px 0 0; font-size: 12px; color: #cbd5e1; }
  .sub-bar { background: var(--navy-dark); color: #e2e8f0; font-size: 12px; padding: 7px 24px; }
  form { padding: 24px; }
  .section-title { font-size: 13px; font-weight: 700; color: var(--navy); border-bottom: 1px solid #e2e8f0; padding-bottom: 5px; margin: 18px 0 12px; text-transform: uppercase; }
  .section-title:first-child { margin-top: 0; }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 14px; }
  label { display: block; font-size: 12px; font-weight: 600; color: #334155; margin-bottom: 5px; }
  input, select, textarea { width: 100%; padding: 9px 11px; border: 1px solid #94a3b8; border-radius: 4px; font-size: 14px; }
  textarea { min-height: 85px; resize: vertical; }
  .full { grid-column: 1 / -1; }
  .actions { margin-top: 20px; display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
  .btn { background: var(--navy); color: #fff; border: none; padding: 11px 20px; border-radius: 4px; font-size: 14px; font-weight: 600; cursor: pointer; }
  .btn:disabled { opacity: 0.6; cursor: not-allowed; }
  .btn-outline { background: #fff; color: var(--navy); border: 1px solid var(--navy); }
  .check-row { display: flex; align-items: center; gap: 8px; font-size: 13px; font-weight: 600; color: var(--navy); }
  .check-row input { width: auto; }

  #printableCaseSheet { display: none; padding: 28px 34px; font-family: "Times New Roman", Times, serif; color: #000; }
  .print-header { text-align: center; border-bottom: 2px solid #000; padding-bottom: 10px; margin-bottom: 14px; }
  .print-header h2 { margin: 0; font-size: 17px; letter-spacing: 0.4px; }
  .print-header p { margin: 3px 0 0; font-size: 11.5px; }
  .print-meta { display: flex; justify-content: space-between; font-size: 13px; font-weight: bold; margin-bottom: 12px; border-bottom: 1px solid #000; padding-bottom: 6px; }
  .print-table { width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 16px; }
  .print-table th, .print-table td { border: 1px solid #000; padding: 7px 9px; text-align: left; vertical-align: top; }
  .print-table th { width: 28%; background: #f3f4f6; }
  .sig-row { display: flex; justify-content: space-between; margin-top: 44px; font-size: 13px; }
  .print-toolbar { background: #eff6ff; border: 1px solid #93c5fd; padding: 12px 18px; margin: 16px 24px; border-radius: 4px; display: none; justify-content: space-between; align-items: center; }

  @media print {
    body { background: #fff; padding: 0; }
    .container { border: none; box-shadow: none; max-width: 100%; }
    .no-print, form, .header, .sub-bar, .print-toolbar { display: none !important; }
    #printableCaseSheet { display: block !important; padding: 0.4in 0.4in 0.4in 0.85in; }
  }
</style>
</head>
<body>

<div class="container">
  <div class="header no-print">
    <h1>INTERNATIONAL SOCIETY FOR HUMAN RIGHTS (ISHR) – INDIAN CHAPTER</h1>
    <p>(Independent International Human Rights Body) • Under UDHR, ICCPR &amp; The Protection of Human Rights Act, 1993 (Act No. 10 of 1994)</p>
  </div>
  <div class="sub-bar no-print">
    National Secretariat Office (NSO): Tirupati &amp; New Delhi | Tel: +91 63744 02778 | Email: ishr.india.secretariat@gmail.com | ishr.indian.info@gmail.com
  </div>

  <div id="printToolbar" class="print-toolbar no-print">
    <div><strong>Case Registered!</strong> Docket ID: <span id="barDocketId"></span></div>
    <div style="display:flex; gap:8px;">
      <button type="button" class="btn" onclick="window.print()">Print Case Sheet Again</button>
      <button type="button" class="btn btn-outline" onclick="newCase()">File New Case</button>
    </div>
  </div>

  <form id="intakeForm" onsubmit="handleIntakeSubmit(event)">
    <div class="section-title">1. Complainant / Victim Particulars</div>
    <div class="grid">
      <div>
        <label>Complainant Full Name *</label>
        <input type="text" id="complainantName" required placeholder="Enter full legal name" />
      </div>
      <div>
        <label>Gender &amp; Age *</label>
        <input type="text" id="genderAge" required placeholder="e.g., Male / 35" />
      </div>
      <div>
        <label>Mobile Number *</label>
        <input type="tel" id="mobile" required placeholder="+91 XXXXX XXXXX" />
      </div>
      <div>
        <label>Email Address</label>
        <input type="email" id="email" placeholder="applicant@example.com" />
      </div>
      <div class="full">
        <label>Full Residential Address, District &amp; State *</label>
        <input type="text" id="addressDistrictState" required placeholder="Door No., Street, Village/Town, District, State, PIN" />
      </div>
    </div>

    <div class="section-title">2. Violation &amp; Respondent Details</div>
    <div class="grid">
      <div>
        <label>Date of Incident *</label>
        <input type="date" id="incidentDate" required />
      </div>
      <div>
        <label>Human Rights Violation Category *</label>
        <select id="violationCategory" required>
          <option value="Custodial / Police Misconduct">Custodial / Police Misconduct</option>
          <option value="Denial of Essential Public Services">Denial of Essential Public Services</option>
          <option value="Administrative Inaction / Negligence">Administrative Inaction / Negligence</option>
          <option value="Women, Child &amp; Senior Citizen Rights">Women, Child &amp; Senior Citizen Rights</option>
          <option value="Workplace / Labour Exploitation">Workplace / Labour Exploitation</option>
          <option value="Land, Eviction &amp; Livelihood Violation">Land, Eviction &amp; Livelihood Violation</option>
          <option value="Other UDHR / ICCPR Violation">Other UDHR / ICCPR Violation</option>
        </select>
      </div>
      <div class="full">
        <label>Respondent Public Authority / Official / Department *</label>
        <input type="text" id="respondentAuthority" required placeholder="Name and office of the authority complained against" />
      </div>
      <div class="full">
        <label>Statement of Facts (Chronological Summary) *</label>
        <textarea id="summaryOfFacts" required placeholder="Describe dates, place of occurrence, witnesses, and violation details..."></textarea>
      </div>
      <div class="full">
        <label>Specific Relief / Intervention Sought from ISHR *</label>
        <textarea id="reliefSought" required placeholder="Specify inquiry, representation, or statutory action requested..."></textarea>
      </div>
    </div>

    <div class="actions no-print">
      <button type="submit" id="submitBtn" class="btn">Submit Case &amp; Auto-Print</button>
      <button type="reset" class="btn btn-outline">Clear</button>
      <label class="check-row">
        <input type="checkbox" id="autoPrintCheck" checked />
        Auto-open Print Dialog on Submit
      </label>
      <span id="statusMsg" style="font-size:13px; color:#334155;"></span>
    </div>
  </form>

  <div id="printableCaseSheet">
    <div class="print-header">
      <h2>INTERNATIONAL SOCIETY FOR HUMAN RIGHTS (ISHR) – INDIAN CHAPTER</h2>
      <p>(Independent International Human Rights Body)</p>
      <p>Under UDHR, ICCPR &amp; The Protection of Human Rights Act, 1993 (Act No. 10 of 1994)</p>
      <p>National Secretariat Office (NSO), Tirupati &amp; New Delhi | Tel: +91 63744 02778 | Email: ishr.india.secretariat@gmail.com</p>
    </div>

    <div class="print-meta">
      <span>CASE DOCKET NO: <span id="pDocketId"></span></span>
      <span>DATE &amp; TIME (IST): <span id="pTimestamp"></span></span>
    </div>

    <table class="print-table">
      <tr><th>Complainant Name</th><td id="pName"></td></tr>
      <tr><th>Gender &amp; Age</th><td id="pGenderAge"></td></tr>
      <tr><th>Mobile / Email</th><td id="pContact"></td></tr>
      <tr><th>Residential Address</th><td id="pAddress"></td></tr>
      <tr><th>Date of Incident</th><td id="pIncidentDate"></td></tr>
      <tr><th>Violation Category</th><td id="pCategory"></td></tr>
      <tr><th>Respondent Authority</th><td id="pRespondent"></td></tr>
      <tr><th>Statement of Facts</th><td id="pFacts" style="white-space:pre-wrap;"></td></tr>
      <tr><th>Relief Sought</th><td id="pRelief" style="white-space:pre-wrap;"></td></tr>
      <tr><th>Registry Status</th><td>Registered at National Secretariat Office (NSO)</td></tr>
    </table>

    <div class="sig-row">
      <div>___________________________<br/>Signature of Complainant</div>
      <div style="text-align:right;">___________________________<br/>Receiving Officer / NSO Seal</div>
    </div>
  </div>
</div>

<script>
  const APPS_SCRIPT_URL = '';

  function generateLocalDocket() {
    const count = Number(localStorage.getItem('ishr_case_seq') || '1000') + 1;
    localStorage.setItem('ishr_case_seq', String(count));
    return 'ISHR-IND-2026-' + count;
  }

  async function handleIntakeSubmit(e) {
    e.preventDefault();
    const btn = document.getElementById('submitBtn');
    const statusMsg = document.getElementById('statusMsg');
    const autoPrint = document.getElementById('autoPrintCheck').checked;

    const payload = {
      complainantName: document.getElementById('complainantName').value.trim(),
      genderAge: document.getElementById('genderAge').value.trim(),
      mobile: document.getElementById('mobile').value.trim(),
      email: document.getElementById('email').value.trim(),
      addressDistrictState: document.getElementById('addressDistrictState').value.trim(),
      incidentDate: document.getElementById('incidentDate').value,
      violationCategory: document.getElementById('violationCategory').value,
      respondentAuthority: document.getElementById('respondentAuthority').value.trim(),
      summaryOfFacts: document.getElementById('summaryOfFacts').value.trim(),
      reliefSought: document.getElementById('reliefSought').value.trim()
    };

    btn.disabled = true;
    statusMsg.textContent = 'Generating Case Sheet...';

    let docketId = generateLocalDocket();
    let timestamp = new Date().toLocaleString('en-IN', { timeZone: 'Asia/Kolkata' });

    if (APPS_SCRIPT_URL) {
      try {
        const res = await fetch(APPS_SCRIPT_URL, {
          method: 'POST',
          headers: { 'Content-Type': 'text/plain;charset=utf-8' },
          body: JSON.stringify(payload)
        });
        const result = await res.json();
        if (result.ok && result.docketId) {
          docketId = result.docketId;
          timestamp = result.timestamp || timestamp;
        }
      } catch (err) {
        console.warn('Offline/Local fallback used:', err);
      }
    }

    document.getElementById('pDocketId').textContent = docketId;
    document.getElementById('barDocketId').textContent = docketId;
    document.getElementById('pTimestamp').textContent = timestamp;
    document.getElementById('pName').textContent = payload.complainantName;
    document.getElementById('pGenderAge').textContent = payload.genderAge;
    document.getElementById('pContact').textContent = payload.mobile + (payload.email ? ' | ' + payload.email : '');
    document.getElementById('pAddress').textContent = payload.addressDistrictState;
    document.getElementById('pIncidentDate').textContent = payload.incidentDate;
    document.getElementById('pCategory').textContent = payload.violationCategory;
    document.getElementById('pRespondent').textContent = payload.respondentAuthority;
    document.getElementById('pFacts').textContent = payload.summaryOfFacts;
    document.getElementById('pRelief').textContent = payload.reliefSought;

    document.getElementById('printableCaseSheet').style.display = 'block';
    document.getElementById('printToolbar').style.display = 'flex';
    statusMsg.textContent = '';
    btn.disabled = false;

    if (autoPrint) {
      setTimeout(() => window.print(), 250);
    }
  }

  function newCase() {
    document.getElementById('intakeForm').reset();
    document.getElementById('printableCaseSheet').style.display = 'none';
    document.getElementById('printToolbar').style.display = 'none';
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }
</script>
</body>
</html>
