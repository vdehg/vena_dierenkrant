
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>De Dierenkrant</title>
<style>
:root {
  --green: #14543b;
  --light: #eaf4ee;
}
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f8f5;
  color: #17231d;
}
header {
  background: white;
  padding: 15px 5%;
  display: flex;
  align-items: center;
  gap: 15px;
  border-bottom: 1px solid #ddd;
}
header img { width: 65px; height: 65px; object-fit: contain; }
header h1 { color: var(--green); margin: 0; }
header p { margin: 5px 0 0; color: #66766c; }
nav { margin-left: auto; display: flex; gap: 8px; }
button {
  background: var(--green);
  color: white;
  border: 0;
  border-radius: 9px;
  padding: 12px 16px;
  cursor: pointer;
  font-weight: bold;
}
button:hover { background: #1d6b4c; }
.secondary { background: var(--light); color: var(--green); }
main { max-width: 1100px; margin: 35px auto; padding: 0 20px; }
.hero {
  background: var(--light);
  padding: 25px;
  border-radius: 18px;
  display: flex;
  align-items: center;
  gap: 20px;
}
.hero img { width: 110px; height: 110px; object-fit: contain; }
.hero h2 { color: var(--green); }
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill,minmax(230px,1fr));
  gap: 16px;
}
.paper,.panel {
  background: white;
  border: 1px solid #dce7df;
  border-radius: 15px;
  padding: 20px;
}
.paper { display: flex; flex-direction: column; min-height: 180px; }
.paper button { margin-top: auto; }
.panel { max-width: 560px; margin: 25px auto; }
.field { display: block; margin: 15px 0; }
.field span { display: block; font-weight: bold; margin-bottom: 7px; }
input {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccd9ce;
  border-radius: 8px;
}
.hidden { display: none; }
.error { color: red; margin: 10px 0; }
.note { color: #66766c; font-size: 13px; }
.admin-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  padding: 12px 0;
  border-bottom: 1px solid #ddd;
}
footer { text-align: center; padding: 30px; color: #77877c; }
@media(max-width:600px) {
  header { flex-wrap: wrap; }
  nav { margin-left: 0; }
  .hero img { width: 75px; }
}
</style>
</head>
<body>

<header>
  <img src="logo.webp" alt="Dierenkrant logo">
  <div>
    <h1>De Dierenkrant</h1>
    <p>Lezen, leren en ontdekken over dieren</p>
  </div>
  <nav>
    <button class="secondary" onclick="show('home')">Kranten</button>
    <button onclick="show('login')">Admin</button>
  </nav>
</header>

<main>

<section id="home">
  <div class="hero">
    <img src="logo.webp" alt="Logo">
    <div>
      <h2>Welkom bij De Dierenkrant!</h2>
      <p>Ontdek onze dierenkranten en leer alles over dieren!</p>
    </div>
  </div>

  <h2>Onze kranten</h2>
  <div class="grid" id="paperGrid"></div>
</section>

<section id="login" class="hidden">
  <div class="panel">
    <h2>Admin login</h2>
    <form id="loginForm">
      <label class="field">
        <span>Gebruikersnaam</span>
        <input id="username" required>
      </label>
      <label class="field">
        <span>Wachtwoord</span>
        <input id="password" type="password" required>
      </label>
      <div class="error" id="loginError"></div>
      <button type="submit">Inloggen</button>
    </form>
  </div>
</section>

<section id="admin" class="hidden">
  <div class="panel">
    <button class="secondary" onclick="show('home')">Uitloggen</button>
    <h2>Kranten beheren</h2>
    <form id="addForm">
      <label class="field">
        <span>Naam van de krant</span>
        <input id="paperName" placeholder="Naam van de krant" required>
      </label>
      <label class="field">
        <span>PDF-bestand</span>
        <input id="pdfFile" type="file" accept=".pdf,application/pdf" required>
      </label>
      <div class="error" id="addError"></div>
      <button type="submit" id="addBtn">Krant toevoegen</button>
    </form>

    <h3>Geplaatste kranten</h3>
    <div id="adminList"></div>
  </div>
</section>

</main>

<footer>
  De Dierenkrant - Een krant vol dierenweetjes
</footer>

<script>
const USERNAME = "vena";
const PASSWORD = "H0nd1408!@";

let db;

function openDB() {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open("dierenkrant", 1);

    request.onupgradeneeded = () => {
      request.result.createObjectStore("papers", {
        keyPath: "id",
        autoIncrement: true
      });
    };

    request.onsuccess = () => {
      db = request.result;
      resolve();
    };

    request.onerror = () => reject(request.error);
  });
}

function getStore(mode = "readonly") {
  return db.transaction("papers", mode).objectStore("papers");
}

function getPapers() {
  return new Promise((resolve, reject) => {
    const request = getStore().getAll();
    request.onsuccess = () => resolve(request.result.reverse());
    request.onerror = () => reject(request.error);
  });
}

function show(page) {
  ["home", "login", "admin"].forEach(id => {
    document.getElementById(id).classList.toggle(
      "hidden", id !== page
    );
  });

  if (page === "home") renderHome();
  if (page === "admin") renderAdmin();
}

function safe(text) {
  return String(text).replace(/[&<>"']/g, c => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#39;"
  })[c]);
}

async function renderHome() {
  const papers = await getPapers();
  const grid = document.getElementById("paperGrid");

  grid.innerHTML = papers.length
    ? papers.map(p => `
      <article class="paper">
        <div style="font-size:35px">📄</div>
        <h3>${safe(p.name)}</h3>
        <p>PDF-krant</p>
        <button onclick="openPaper(${p.id})">
          Open krant
        </button>
      </article>
    `).join("")
    : "<p>Er zijn nog geen kranten toegevoegd.</p>";
}

async function openPaper(id) {
  const papers = await getPapers();
  const paper = papers.find(p => p.id === id);

  if (!paper) return;

  const url = URL.createObjectURL(paper.file);
  window.open(url, "_blank");
  setTimeout(() => URL.revokeObjectURL(url), 60000);
}

document.getElementById("loginForm").onsubmit = event => {
  event.preventDefault();

  if (
    document.getElementById("username").value === USERNAME &&
    document.getElementById("password").value === PASSWORD
  ) {
    document.getElementById("loginError").textContent = "";
    document.getElementById("password").value = "";
    show("admin");
  } else {
    document.getElementById("loginError").textContent =
      "Gebruikersnaam of wachtwoord is niet juist.";
  }
};

document.getElementById("addForm").onsubmit = async event => {
  event.preventDefault();

  const name = document.getElementById("paperName").value.trim();
  const file = document.getElementById("pdfFile").files[0];
  const error = document.getElementById("addError");

  error.textContent = "";

  if (!file || file.type !== "application/pdf") {
    error.textContent = "Kies een geldig PDF-bestand.";
    return;
  }

  try {
    await new Promise((resolve, reject) => {
      const request = getStore("readwrite").add({
        name: name,
        file: file
      });

      request.onsuccess = resolve;
      request.onerror = () => reject(request.error);
    });

    document.getElementById("paperName").value = "";
    document.getElementById("pdfFile").value = "";

    renderAdmin();
    renderHome();

    alert("De krant is toegevoegd!");
  } catch (e) {
    error.textContent = "Opslaan is niet gelukt.";
  }
};

async function renderAdmin() {
  const papers = await getPapers();
  const list = document.getElementById("adminList");

  list.innerHTML = papers.length
    ? papers.map(p => `
      <div class="admin-row">
        <strong>${safe(p.name)}</strong>
        <button class="secondary"
          onclick="deletePaper(${p.id})">
          Verwijderen
        </button>
      </div>
    `).join("")
    : "<p>Nog geen kranten toegevoegd.</p>";
}

async function deletePaper(id) {
  if (!confirm("Weet je zeker dat je deze krant wilt verwijderen?"))
    return;

  await new Promise(resolve => {
    const request = getStore("readwrite").delete(id);
    request.onsuccess = resolve;
  });

  renderAdmin();
  renderHome();
}

openDB().then(renderHome).catch(() => {
  document.getElementById("paperGrid").textContent =
    "Opslag kon niet worden gestart.";
});
</script>

</body>
</html>
