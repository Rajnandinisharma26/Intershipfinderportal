<script>
// Default Data
let defaultOpportunities = [
  {id: 1, type: "Internship", title: "Web Development Intern", company: "TechSpark Jaipur", loc: "Jaipur / Remote", pay: "₹10,000 / month", skills: "HTML, CSS, JavaScript", cat: "Technical", desc: "Build real websites, learn React, and collaborate with senior developers."},
  {id: 2, type: "Internship", title: "Digital Marketing Intern", company: "GrowthPulse Media", loc: "Remote", pay: "₹8,000 / month", skills: "SEO, Social Media, Canva", cat: "Marketing", desc: "Manage Instagram campaigns, write blogs, and analyze Google Analytics."},
  {id: 3, type: "Internship", title: "UI/UX Design Intern", company: "PixelCraft Studio", loc: "Bengaluru / Remote", pay: "₹12,000 / month", skills: "Figma, Wireframing, Prototyping", cat: "Design", desc: "Design mobile app interfaces and conduct user research."},
  {id: 4, type: "Job", title: "Junior Frontend Developer", company: "InfoBridge Solutions", loc: "Jaipur", pay: "₹4.5 LPA", skills: "React, Tailwind CSS, Git", cat: "Technical", desc: "Full-time role building responsive web applications for global clients."},
  {id: 5, type: "Job", title: "Business Development Executive", company: "ScaleUp India", loc: "Delhi NCR", pay: "₹5.0 LPA + Incentives", skills: "Communication, CRM, Sales", cat: "Marketing", desc: "Drive B2B partnerships and onboard new enterprise clients."}
];

let questionsData = [
  {cat: "Technical", q: "What is the difference between let, const, and var in JavaScript?", a: "var is function-scoped and hoisted, whereas let and const are block-scoped. const cannot be reassigned after declaration."},
  {cat: "Technical", q: "Explain RESTful APIs in simple terms.", a: "A REST API uses standard HTTP methods (GET, POST, PUT, DELETE) to allow different software systems to communicate over the web using stateless requests."},
  {cat: "HR", q: "Tell me about yourself.", a: "Structure your answer using Present (current role/education), Past (relevant projects/internships), and Future (why you want this role)."},
  {cat: "HR", q: "What is your biggest weakness?", a: "Mention a real, non-critical skill you are actively improving—such as public speaking—and explain the steps you're taking to get better."},
  {cat: "Aptitude", q: "A train 150m long passes a pole in 15 seconds. What is its speed in km/hr?", a: "Speed = 150m / 15s = 10 m/s. Multiply by 18/5 to convert to km/hr = 36 km/hr."},
  {cat: "Marketing", q: "What is the difference between SEO and SEM?", a: "SEO focuses on earning organic traffic through content and optimization, while SEM involves paid advertising (like Google Ads) for immediate visibility."},
  {cat: "Finance", q: "What is Working Capital?", a: "Working Capital = Current Assets minus Current Liabilities. It measures a company's short-term liquidity and operational efficiency."}
];

// State Initialization (with localStorage)
let opportunities = JSON.parse(localStorage.getItem('if_opps')) || defaultOpportunities;
let applications = JSON.parse(localStorage.getItem('if_apps')) || [];
let currentUser = JSON.parse(localStorage.getItem('if_user')) || {name: "Guest User", email: "", role: "Student"};

let activeInternCat = "All";
let activeJobCat = "All";
let activeQCat = "All";

// Navigation
function show(sectionId) {
  ['home', 'internships', 'jobs', 'questions', 'dashboard', 'post', 'auth'].forEach(id => {
    document.getElementById(id).classList.add('hidden');
  });
  document.getElementById(sectionId).classList.remove('hidden');

  document.querySelectorAll('nav a').forEach(a => a.classList.remove('active'));
  const navEl = document.getElementById('n-' + sectionId);
  if (navEl) navEl.classList.add('active');

  if (sectionId === 'dashboard') renderDashboard();
  window.scrollTo(0, 0);
}

// Render Card Helper
function createCard(item) {
  const isApplied = applications.some(app => app.oppId === item.id && app.userEmail === currentUser.email && currentUser.email !== "");
  return `
    <div class="card">
      <span class="tag">${item.type}</span>
      <span class="tag" style="background:#f1f5f9;color:#334155">${item.cat}</span>
      <h3>${item.title}</h3>
      <div class="meta">🏢 <b>${item.company}</b> • 📍 ${item.loc}</div>
      <div class="price">💰 ${item.pay}</div>
      <p style="font-size:13px;color:#475569;margin-bottom:10px">${item.desc}</p>
      <div class="meta" style="margin-bottom:12px">🛠 Skills: ${item.skills}</div>
      <button class="btn" style="width:100%;${isApplied ? 'background:var(--green)' : ''}" 
        onclick="applyNow(${item.id})" ${isApplied ? 'disabled' : ''}>
        ${isApplied ? 'Applied ✅' : 'Apply Now →'}
      </button>
    </div>
  `;
}

// Render All Views
function renderAll() {
  // Featured Home
  const interns = opportunities.filter(o => o.type === "Internship");
  const jobs = opportunities.filter(o => o.type === "Job");
  document.getElementById('featured').innerHTML = interns.slice(0, 3).map(createCard).join('');
  document.getElementById('featuredJobs').innerHTML = jobs.slice(0, 3).map(createCard).join('');

  // Internships Page
  const filteredInterns = activeInternCat === "All" ? interns : interns.filter(i => i.cat === activeInternCat);
  document.getElementById('internList').innerHTML = filteredInterns.length ? filteredInterns.map(createCard).join('') : '<p>No internships found in this category.</p>';

  // Jobs Page
  const filteredJobs = activeJobCat === "All" ? jobs : jobs.filter(j => j.cat === activeJobCat);
  document.getElementById('jobList').innerHTML = filteredJobs.length ? filteredJobs.map(createCard).join('') : '<p>No jobs found in this category.</p>';

  // Questions Page
  const filteredQs = activeQCat === "All" ? questionsData : questionsData.filter(q => q.cat === activeQCat);
  document.getElementById('qList').innerHTML = filteredQs.map(q => `
    <div class="qbox">
      <span class="badge">${q.cat}</span>
      <p style="margin:8px 0"><b>Q: ${q.q}</b></p>
      <p style="font-size:14px;color:#334155"><b>Ans:</b> ${q.a}</p>
    </div>
  `).join('');

  // User Info
  document.getElementById('userInfo').innerText = `${currentUser.name} (${currentUser.role})`;
}

// Setup Category Pills
function setupPills() {
  const cats = ["All", "Technical", "Marketing", "Design", "Finance"];
  document.getElementById('internFilters').innerHTML = cats.map(c => 
    `<div class="pill ${activeInternCat === c ? 'active' : ''}" onclick="activeInternCat='${c}';setupPills();renderAll()">${c}</div>`
  ).join('');

  document.getElementById('jobFilters').innerHTML = cats.map(c => 
    `<div class="pill ${activeJobCat === c ? 'active' : ''}" onclick="activeJobCat='${c}';setupPills();renderAll()">${c}</div>`
  ).join('');

  const qCats = ["All", "Technical", "HR", "Aptitude", "Marketing", "Finance"];
  document.getElementById('qFilters').innerHTML = qCats.map(c => 
    `<div class="pill ${activeQCat === c ? 'active' : ''}" onclick="activeQCat='${c}';setupPills();renderAll()">${c}</div>`
  ).join('');
}

// Search Functionality
function doSearch() {
  const query = document.getElementById('searchInput').value.toLowerCase().trim();
  const type = document.getElementById('searchType').value;

  let results = opportunities.filter(o => 
    (o.title.toLowerCase().includes(query) || o.skills.toLowerCase().includes(query) || o.company.toLowerCase().includes(query))
  );

  if (type === 'internship') {
    results = results.filter(o => o.type === 'Internship');
    show('internships');
    document.getElementById('internList').innerHTML = results.length ? results.map(createCard).join('') : '<p>No matching internships found.</p>';
  } else if (type === 'job') {
    results = results.filter(o => o.type === 'Job');
    show('jobs');
    document.getElementById('jobList').innerHTML = results.length ? results.map(createCard).join('') : '<p>No matching jobs found.</p>';
  } else {
    show('internships');
    document.getElementById('internList').innerHTML = results.length ? results.map(createCard).join('') : '<p>No matching opportunities found.</p>';
  }
}

// Apply Action
function applyNow(oppId) {
  if (!currentUser.email) {
    alert("Please login or enter your name & email first to apply!");
    show('auth');
    return;
  }
  const opp = opportunities.find(o => o.id === oppId);
  applications.push({
    id: Date.now(),
    oppId: opp.id,
    title: opp.title,
    company: opp.company,
    applicant: currentUser.name,
    userEmail: currentUser.email,
    status: "Under Review"
  });
  localStorage.setItem('if_apps', JSON.stringify(applications));
  alert(`Successfully applied for ${opp.title} at ${opp.company}!`);
  renderAll();
}

// Post New Opportunity
function postOpportunity() {
  const type = document.getElementById('pType').value;
  const title = document.getElementById('pTitle').value.trim();
  const company = document.getElementById('pCompany').value.trim();
  const loc = document.getElementById('pLocation').value.trim();
  const pay = document.getElementById('pPay').value.trim();
  const skills = document.getElementById('pSkills').value.trim();
  const desc = document.getElementById('pDesc').value.trim();

  if (!title || !company || !pay) {
    alert("Please fill in at least Title, Company, and Stipend/Salary.");
    return;
  }

  opportunities.unshift({
    id: Date.now(),
    type,
    title,
    company,
    loc: loc || "Remote",
    pay,
    skills: skills || "General",
    cat: "Technical",
    desc: desc || "Exciting opportunity to grow your career."
  });

  localStorage.setItem('if_opps', JSON.stringify(opportunities));
  alert("Opportunity Published Successfully! 🎉");
  
  // Clear form
  ['pTitle', 'pCompany', 'pLocation', 'pPay', 'pSkills', 'pDesc'].forEach(id => document.getElementById(id).value = '');
  renderAll();
  show(type === 'Internship' ? 'internships' : 'jobs');
}

// Login / Profile
function login() {
  const name = document.getElementById('uName').value.trim();
  const email = document.getElementById('uEmail').value.trim();
  const role = document.getElementById('uRole').value;

  if (!name || !email) {
    alert("Please enter both your Name and Email.");
    return;
  }

  currentUser = {name, email, role};
  localStorage.setItem('if_user', JSON.stringify(currentUser));
  alert(`Welcome, ${name}!`);
  renderAll();
  show('dashboard');
}

// Dashboard Rendering
function renderDashboard() {
  const myApps = applications.filter(a => a.userEmail === currentUser.email);
  document.getElementById('appCount').innerText = myApps.length;

  document.getElementById('myApps').innerHTML = myApps.length ? myApps.map(a => `
    <div class="card" style="margin-bottom:10px;display:flex;justify-content:space-between;align-items:center">
      <div><b>${a.title}</b> at ${a.company}</div>
      <span class="badge" style="background:#dcfce7;color:#166534">${a.status}</span>
    </div>
  `).join('') : '<p style="color:#64748b;font-size:14px">You haven\'t applied to any roles yet.</p>';

  document.getElementById('allApps').innerHTML = applications.length ? applications.map((a, idx) => `
    <div class="card" style="margin-bottom:10px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px">
      <div><b>${a.applicant}</b> (${a.userEmail}) applied for <b>${a.title}</b></div>
      <select style="width:auto;margin:0;padding:6px" onchange="updateStatus(${idx}, this.value)">
        <option ${a.status === 'Under Review' ? 'selected' : ''}>Under Review</option>
        <option ${a.status === 'Shortlisted' ? 'selected' : ''}>Shortlisted</option>
        <option ${a.status === 'Rejected' ? 'selected' : ''}>Rejected</option>
      </select>
    </div>
  `).join('') : '<p style="color:#64748b;font-size:14px">No applications received yet.</p>';
}

function updateStatus(index, newStatus) {
  applications[index].status = newStatus;
  localStorage.setItem('if_apps', JSON.stringify(applications));
  renderDashboard();
}

// Initialize App
setupPills();
renderAll();
</script>
</body>
</html>
