let patients = [];
let appointments = [];
let reports = [];
let currentLang = "ar";

const translations = {
  ar: {
    dashboard: "???? ??????",
    addPatient: "????? ????",
    appointments: "????????",
    reports: "????????",
    stats: "??????????",
    login: "????? ??????",
    password: "???? ??????"
  },
  en: {
    dashboard: "Dashboard",
    addPatient: "Add Patient",
    appointments: "Appointments",
    reports: "Reports",
    stats: "Statistics",
    login: "Login",
    password: "Password"
  }
};

function setLanguage(lang) {
  currentLang = lang;
  document.documentElement.lang = lang;
  document.body.style.direction = lang === "ar" ? "rtl" : "ltr";
  document.getElementById("dashboardTitle").textContent = translations[lang].dashboard;
  document.getElementById("addPatientBtn").textContent = translations[lang].addPatient;
  document.getElementById("addAppointmentBtn").textContent = translations[lang].appointments;
  document.getElementById("addReportBtn").textContent = translations[lang].reports;
  document.getElementById("navDashboard").textContent = translations[lang].dashboard;
  document.getElementById("navPatients").textContent = translations[lang].addPatient;
  document.getElementById("navAppointments").textContent = translations[lang].appointments;
  document.getElementById("navReports").textContent = translations[lang].reports;
  document.getElementById("navStats").textContent = translations[lang].stats;
  document.getElementById("loginTitle").textContent = translations[lang].login;
  document.getElementById("passwordInput").placeholder = translations[lang].password;
}

function checkPassword() {
  const pass = document.getElementById("passwordInput").value;
  const correct = "1234";
  if (pass === correct) {
    document.getElementById("login-screen").classList.add("hidden");
    document.getElementById("navbar").classList.remove("hidden");
    showScreen("dashboard");
  } else {
    alert("? ???? ?????? ??? ?????");
  }
}

function showScreen(id) {
  document.querySelectorAll(".screen").forEach(s => s.classList.add("hidden"));
  document.getElementById(id).classList.remove("hidden");
  if (id === "dashboard") updateStats();
  if (["patients", "appointments", "reports"].includes(id)) renderLists();
}

function savePatient() {
  const name = document.getElementById("patientName").value;
  const phone = document.getElementById("patientPhone").value;
  const address = document.getElementById("patientAddress").value;
  patients.push({ name, phone, address });
  alert("? ?? ??? ??????");
  showScreen("dashboard");
}

function saveReport() {
  const complaint = document.getElementById("chiefComplaint").value;
  const diagnosis = document.getElementById("diagnosis").value;
  const plan = document.getElementById("treatmentPlan").value;
  const image = document.getElementById("reportImage").files[0];
  reports.push({ complaint, diagnosis, plan, image });
  alert("? ?? ??? ???????");
  showScreen("dashboard");
}

function setReminder() {
  const timeInput = document.getElementById("appointmentTime").value;
  const patient = document.getElementById("appointmentPatient").value;
  const type = document.getElementById("appointmentType").value;
  appointments.push({ patient, timeInput, type });

  const appointmentTime = new Date(timeInput);
  const now = new Date();
  const diff = appointmentTime - now - (30 * 60 * 1000);

  if (diff > 0) {
    setTimeout(() => {
      alert(`? ?????: ???? ???? ?? ${patient} ??? 30 ?????`);
    }, diff);
    alert("?? ??? ??????? ?????");
  } else {
    alert("????? ?????? ???? ???? ?? ??? ????");
  }

  showScreen("dashboard");
}

function updateStats() {
  document.getElementById("patientCount").textContent = patients.length;
  document.getElementById("appointmentCount").textContent = appointments.length;
  document.getElementById("reportCount").textContent = reports.length;
}

function renderLists() {
  document.getElementById("patientList").innerHTML = patients.map(p => `<li>${p.name} - ${p.phone}</li>`).join('');
  document.getElementById("appointmentList").innerHTML = appointments.map(a => `<li>${a.patient} - ${a.timeInput}</li>`).join('');
  document.getElementById("reportList").innerHTML = reports.map(r => `<li>${r.diagnosis}</li>`).join('');
}

function exportPDF() {
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF();
  doc.text("????? DentalTrack", 10, 10);
  reports.forEach((r, i) => {
    doc.text(`????? ${i + 1}: ${r.diagnosis}`, 10, 20 + i * 10);
  });
  doc.save("DentalTrack_Report.pdf");
}