<!DOCTYPE html>  
<html>  
<head>  
<title>Life Money Simulator</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<style>  
body {  
    margin:0;  
    background:black;  
    color:white;  
    font-family:Arial, sans-serif;  
    text-align:center;  
}  
  
#container {  
    max-width:750px;  
    margin:0 auto;  
    padding:15px;  
}  
  
h1 {  
    margin-top:10px;  
    font-size:32px;  
}  
  
input, select {  
    width:90%;  
    padding:12px;  
    margin-top:10px;  
    border-radius:8px;  
    border:none;  
    font-size:20px;  
}  
  
button {  
    width:90%;  
    padding:14px;  
    margin-top:12px;  
    font-size:22px;  
    border:none;  
    border-radius:10px;  
    background:white;  
    color:black;  
}  
  
button:active {  
    transform:scale(0.97);  
}  
  
#stats {  
    margin-top:12px;  
    font-size:18px;  
    text-align:left;  
}  
  
#eventLog {  
    margin-top:18px;  
    min-height:130px;  
    background:#111;  
    padding:12px;  
    border-radius:10px;  
    font-size:18px;  
    text-align:left;  
}  
  
#choices button {  
    font-size:20px;  
    margin-top:8px;  
}  
  
.sectionTitle {  
    margin-top:16px;  
    margin-bottom:8px;  
    font-weight:bold;  
    text-align:left;  
    font-size:20px;  
}  
  
/* Person Menu */  
#personMenu {  
    position:fixed;  
    top:0;  
    left:0;  
    width:100%;  
    height:100%;  
    background:black;  
    z-index:2000;  
    display:none;  
    padding-top:40px;  
}  
  
#personMenu h2 {  
    font-size:28px;  
    margin-bottom:20px;  
}  
  
#personMenuContent {  
    text-align:left;  
    padding:20px;  
    font-size:20px;  
}  
  
.personBtn {  
    width:85%;  
    margin-top:20px;  
    padding:14px;  
    font-size:22px;  
    border:none;  
    border-radius:10px;  
    background:white;  
    color:black;  
}  
  
#leaderboardBox {  
    margin-top:25px;  
    font-size:20px;  
    background:#111;  
    padding:15px;  
    border-radius:10px;  
    text-align:left;  
}  
</style>  
</head>  
  
<body>  
<div id="container">  
  <h1>Life Money Simulator</h1>  
  
  <div id="startScreen">  
      <h2>Create Your Character</h2>  
      <input id="nameInput" placeholder="Your Name">  
      <select id="countryInput">  
          <option value="">Select Country</option>  
          <option>America</option>  
          <option>Switzerland</option>  
          <option>Brazil</option>  
          <option>Guatemala</option>  
          <option>Russia</option>  
          <option>Iran</option>  
          <option>Congo</option>  
          <option>Ghana</option>  
          <option>China</option>  
          <option>India</option>  
      </select>  
      <button id="startBtn">Start Life</button>  
  </div>  
  
  <div id="gameScreen" style="display:none;">  
      <div id="stats"></div>  
  
      <div class="sectionTitle">Actions</div>  
      <button id="ageBtn">Age Up</button>  
      <button id="careerBtn">Career Action</button>  
      <button id="personBtn">Person Menu</button>  
  
      <div id="choices"></div>  
  
      <div class="sectionTitle">This Year</div>  
      <div id="eventLog"></div>  
  </div>  
  
  <div id="personMenu">  
      <h2 id="pmName"></h2>  
      <div id="personMenuContent"></div>  
  
      <button class="personBtn" id="pmEmigrateBtn">Emigrate</button>  
      <button class="personBtn" id="pmForfeitBtn">Forfeit Life</button>  
      <button class="personBtn" id="pmCloseBtn">Close</button>  
  
      <div id="leaderboardBox">  
          <h3>Leaderboard (Top 10)</h3>  
          <div id="leaderboardEntries"></div>  
      </div>  
  </div>  
</div>  
  
<script> /* ============================  
   CORE GAME STATE  
============================ */  
  
let state = {  
    name: "",  
    country: "",  
    socialClass: "",  
    age: 0,  
    money: 0,  
    alive: true,  
    jailYears: 0,  
  
    intelligence: 0,  
    happiness: 0,  
    workEthic: 0,  
  
    careerType: null,  
    careerName: null,  
    careerTier: 0,  
  
    luckInfo: null,  
    bizIncome: 0,  
  
    hasBeenToJail: false,  
    currentCountryMultiplier: 1.0  
};  
  
  
/* ============================  
   COUNTRY MULTIPLIERS  
============================ */  
  
const countryMultipliers = {  
    "America": 1.0,  
    "Switzerland": 1.0,  
    "Brazil": 0.75,  
    "Iran": 0.65,  
    "Russia": 0.65,  
    "Ghana": 0.60,  
    "India": 0.50,  
    "China": 0.50,  
    "Guatemala": 0.50,  
    "Congo": 0.50  
};  
  
  
/* ============================  
   CLASS PROBABILITIES BY COUNTRY  
============================ */  
  
const countries = {  
    "America":      {lower:0.33, middle:0.34, upper:0.33},  
    "Switzerland":  {lower:0.10, middle:0.45, upper:0.45},  
    "Brazil":       {lower:0.40, middle:0.40, upper:0.20},  
    "Guatemala":    {lower:0.50, middle:0.40, upper:0.10},  
    "Russia":       {lower:0.35, middle:0.50, upper:0.15},  
    "Iran":         {lower:0.30, middle:0.40, upper:0.30},  
    "Congo":        {lower:0.50, middle:0.40, upper:0.10},  
    "Ghana":        {lower:0.45, middle:0.45, upper:0.10},  
    "China":        {lower:0.55, middle:0.35, upper:0.10},  
    "India":        {lower:0.45, middle:0.40, upper:0.15}  
};  
  
  
/* ============================  
   UNIVERSITY LISTS (FLAVOR ONLY)  
============================ */  
  
const universities = {  
    "America": [  
        "Rice University",  
        "Washington University",  
        "UCLA",  
        "Vanderbilt University"  
    ],  
    "Switzerland": [  
        "Universität Bern",  
        "Universität Zürich",  
        "Zürich Institute of Science"  
    ],  
    "Brazil": [  
        "Sao Paolo University",  
        "Rio Universidade",  
        "Universidade Belem"  
    ],  
    "Guatemala": [  
        "Universidad de Guatemala"  
    ],  
    "Russia": [  
        "Moskva University",  
        "St. Petersburg University"  
    ],  
    "Iran": [  
        "Tehran University",  
        "Bandar-e Abbas University",  
        "Tehran Institute of Engineering"  
    ],  
    "Congo": [  
        "Kinshasa University",  
        "Mbuji-Maye College"  
    ],  
    "Ghana": [  
        "Accra University",  
        "Ghana Institute of Technology"  
    ],  
    "China": [  
        "Hong Kong College",  
        "Shanghai Institute",  
        "Chongqing University"  
    ],  
    "India": [  
        "Delhi University",  
        "Kolkata Institute of Tech",  
        "Mumbai University"  
    ]  
};  
  
  
/* ============================  
   COLLEGE JOBS + LADDER  
============================ */  
  
const collegeJobs = [  
    "Architect", "Engineer", "Lawyer", "Doctor",  
    "Salesman", "Scientist", "Analyst", "Factory admin"  
];  
  
const collegeLadder = [  
    {name:"Intern", salary:75000},  
    {name:"Cubicle", salary:115000},  
    {name:"Lower management", salary:180000},  
    {name:"Middle management", salary:250000},  
    {name:"Upper management", salary:350000},  
    {name:"Board", salary:500000},  
    {name:"CEO", salary:700000},  
    {name:"Owner", salary:1000000}  
];  
  
  
/* ============================  
   LUCK CAREERS  
============================ */  
  
const luckCareerPool = [  
    {name:"Wrestler", entry:70000, breakChance:0.15, star:700000, sport:true},  
    {name:"Chef", entry:70000, breakChance:0.10, star:600000, sport:false},  
    {name:"Influencer", entry:75000, breakChance:0.05, star:900000, sport:false},  
    {name:"Athlete", entry:160000, breakChance:0.20, star:850000, sport:true},  
    {name:"Race car driver", entry:50000, breakChance:0.15, star:700000, sport:true},  
    {name:"Actor", entry:80000, breakChance:0.15, star:800000, sport:false}  
];  
  
  
/* ============================  
   MAFIA LADDER  
============================ */  
  
const mafiaLadder = [  
    {name:"Associate", salary:50000},  
    {name:"Friend", salary:75000},  
    {name:"Gunman", salary:100000},  
    {name:"Tool", salary:150000},  
    {name:"Brother", salary:220000},  
    {name:"Underboss", salary:500000},  
    {name:"Father", salary:700000},  
    {name:"Grandfather", salary:800000},  
    {name:"Boss", salary:1200000}  
];  
  
  
/* ============================  
   HELPER FUNCTIONS  
============================ */  
  
function randChoice(arr) {  
    return arr[Math.floor(Math.random() * arr.length)];  
}  
  
function rollClass(country) {  
    const p = countries[country];  
    const r = Math.random();  
    if (r < p.lower) return "lower";  
    if (r < p.lower + p.middle) return "middle";  
    return "upper";  
}  
  
function moneyFmt(x) {  
    return "$" + Math.round(x).toLocaleString();  
}  
  
function log(msg) {  
    eventLog.innerHTML = msg;  
}  
  
function appendLog(msg) {  
    eventLog.innerHTML += "<br>" + msg;  
} /* ============================  
   UPDATE STATS ON SCREEN  
============================ */  
  
function updateStats() {  
    statsDiv.innerHTML =  
      `<h2>${state.name}, Age ${state.age}</h2>  
       <p><b>Country:</b> ${state.country}</p>  
       <p><b>Class:</b> ${state.socialClass}</p>  
       <p><b>Money:</b> ${moneyFmt(state.money)}</p>  
       <p><b>Intelligence:</b> ${state.intelligence}</p>  
       <p><b>Happiness:</b> ${state.happiness}</p>  
       <p><b>Work Ethic:</b> ${state.workEthic}</p>  
       <p><b>Career:</b> ${state.careerType ? state.careerName : "None"}</p>  
       <p><b>Status:</b> ${  
          !state.alive ? "Deceased" :  
          state.jailYears > 0 ? "In jail ("+state.jailYears+" yrs left)" :  
          "Free"  
       }</p>`;  
}  
  
  
/* ============================  
   START GAME  
============================ */  
  
document.getElementById("startBtn").onclick = () => {  
  
    const name = document.getElementById("nameInput").value.trim();  
    const country = document.getElementById("countryInput").value;  
  
    if (!name || !country) {  
        alert("Enter name and pick country.");  
        return;  
    }  
  
    state.name = name;  
    state.country = country;  
    state.socialClass = rollClass(country);  
    state.currentCountryMultiplier = countryMultipliers[country] || 1.0;  
  
    // Random traits  
    state.intelligence = Math.floor(Math.random()*40) + 60;  
    state.happiness = Math.floor(Math.random()*40) + 60;  
    state.workEthic = Math.floor(Math.random()*40) + 60;  
  
    state.age = 0;  
    state.money = 0;  
    state.alive = true;  
    state.jailYears = 0;  
    state.hasBeenToJail = false;  
  
    startScreen.style.display = "none";  
    gameScreen.style.display = "block";  
  
    log(`You were born in ${country} into a ${state.socialClass} class family.`);  
    updateStats();  
};  
  
  
/* ============================  
   AGE UP BUTTON  
============================ */  
  
document.getElementById("ageBtn").onclick = () => {  
  
    if (!state.alive) {  
        log("You are dead. Restart to play again.");  
        return;  
    }  
  
    // If currently in jail  
    if (state.jailYears > 0) {  
        state.age++;  
        state.jailYears--;  
        log("You spend the year in jail.");  
  
        if (state.jailYears === 0) {  
            appendLog(" You are released from jail and can choose a new path.");  
            state.careerType = null;  
            state.careerName = null;  
            state.careerTier = 0;  
            state.hasBeenToJail = true;  
        }  
  
        updateStats();  
        return;  
    }  
  
    // Natural age-up  
    state.age++;  
  
    // Natural death chance (old age)  
    if (state.age >= 85 && Math.random() < 0.20) {  
        state.alive = false;  
        log(`You passed away peacefully at age ${state.age}.`);  
        finalizeLife();  
        return;  
    }  
  
    // Age-specific events  
    if (state.age === 6) {  
        log("You start school. Intelligence +3.");  
        state.intelligence += 3;  
  
    } else if (state.age === 14) {  
        log("You are now old enough for small jobs. Use Career Action to work.");  
  
    } else if (state.age === 18) {  
        log("You become an adult. Use Career Action to choose your life path.");  
  
    } else {  
        runYearEvent();  
    }  
  
    updateStats();  
};  
  
  
/* ============================  
   RANDOM YEARLY EVENTS  
   (BitLife style — almost every year)  
============================ */  
  
function runYearEvent() {  
    const r = Math.random();  
  
    // Extremely rare random death  
    if (r < 0.005) {  
        state.alive = false;  
        log("You were shot in a random incident and died.");  
        finalizeLife();  
        return;  
    }  
  
    // CHILD EMIGRATION EVENT  
    if (state.age < 18 && r < 0.02) {  
        triggerChildEmigrationEvent();  
        return;  
    }  
  
    // CLASS-BASED INHERITANCE  
    if (r < 0.07) {  
        let amt = 0;  
        if (state.socialClass === "lower") amt = 10000;  
        else if (state.socialClass === "middle") amt = 50000;  
        else amt = 200000;  
  
        state.money += amt;  
        log(`You inherited ${moneyFmt(amt)} from a distant relative.`);  
        return;  
    }  
  
    // Side hustle begins  
    if (r < 0.12) {  
        state.bizIncome = (state.bizIncome || 0) + 10000;  
        log("You start a tiny side hustle. It earns +$10k/year.");  
        return;  
    }  
  
    // Side hustle ends  
    if (r < 0.17 && state.bizIncome > 0) {  
        state.bizIncome = Math.max(0, state.bizIncome - 10000);  
        log("Your side hustle ends.");  
        return;  
    }  
  
    // Sickness  
    if (r < 0.25) {  
        state.money = Math.max(0, state.money - 5000);  
        log("You got sick and paid $5,000.");  
        return;  
    }  
  
    // House repairs  
    if (r < 0.35) {  
        state.money = Math.max(0, state.money - 10000);  
        log("Your house needed $10,000 of repairs.");  
        return;  
    }  
  
    // Work Ethic boost  
    if (r < 0.45) {  
        state.workEthic++;  
        log("You had a productive year. Work Ethic +1.");  
        return;  
    }  
  
    // Happiness drop  
    if (r < 0.50) {  
        state.happiness = Math.max(0, state.happiness - 5);  
        log("A stressful year. Happiness -5.");  
        return;  
    }  
  
    // Lottery win  
    if (r < 0.505) {  
        state.money += 300000;  
        log("LUCKY! You win $300,000 in a local lottery!");  
        return;  
    }  
  
    // Mild random good  
    if (r < 0.70) {  
        let gain = Math.floor(Math.random()*500) + 50;  
        state.money += gain;  
        log(`A calm but lucky year: +${moneyFmt(gain)}.`);  
        return;  
    }  
  
    // Mild random bad  
    if (r < 0.90) {  
        let loss = Math.floor(Math.random()*200) + 20;  
        state.money = Math.max(0, state.money - loss);  
        log(`A costly year: -${moneyFmt(loss)}.`);  
        return;  
    }  
  
    log("A calm, uneventful year passes.");  
}  
  
  
/* ============================  
   CHILD EMIGRATION EVENT  
============================ */  
  
function triggerChildEmigrationEvent() {  
    log("Your family has a chance to emigrate to another country.");  
    choicesDiv.innerHTML =  
      `<button onclick="acceptChildMove()">Move Countries</button>  
       <button onclick="declineChildMove()">Stay</button>`;  
}  
  
window.acceptChildMove = function() {  
  
    // Class drops by one if child  
    if (state.socialClass === "upper") state.socialClass = "middle";  
    else if (state.socialClass === "middle") state.socialClass = "lower";  
  
    const all = Object.keys(countryMultipliers).filter(c => c !== state.country);  
    const newCountry = randChoice(all);  
  
    state.country = newCountry;  
    state.currentCountryMultiplier = countryMultipliers[newCountry];  
  
    log(`Your family emigrated to ${newCountry}. Your class is now ${state.socialClass}.`);  
  
    choicesDiv.innerHTML = "";  
    updateStats();  
};  
  
window.declineChildMove = function() {  
    log("Your family decided not to emigrate.");  
    choicesDiv.innerHTML = "";  
}; /* ============================  
   CAREER ACTION BUTTON  
============================ */  
  
document.getElementById("careerBtn").onclick = () => {  
  
    if (!state.alive) {  
        log("You are dead.");  
        return;  
    }  
    if (state.jailYears > 0) {  
        log("You cannot perform career actions in jail.");  
        return;  
    }  
  
    choicesDiv.innerHTML = "";  
  
    if (!state.careerType) {  
        if (state.age < 14) {  
            log("You are too young to work.");  
            return;  
        }  
        if (state.age < 18) {  
            showTeenJobChoice();  
            return;  
        }  
        showAdultCareerOptions();  
    } else {  
        runCareerYear();  
    }  
};  
  
  
/* ============================  
   TEEN JOB (14–17)  
============================ */  
  
function showTeenJobChoice() {  
    choicesDiv.innerHTML =  
      `<button onclick="takeTeenJob()">Take small job ($500)</button>  
       <button onclick="skipTeenJob()">Skip</button>`;  
    log("You consider taking a small job.");  
}  
  
window.takeTeenJob = function() {  
    let pay = 500 * state.currentCountryMultiplier;  
    state.money += pay;  
    state.workEthic += 2;  
    log(`You work a small job and earn ${moneyFmt(pay)}. Work Ethic +2.`);  
    choicesDiv.innerHTML = "";  
    updateStats();  
};  
  
window.skipTeenJob = function() {  
    log("You skip working this year.");  
    choicesDiv.innerHTML = "";  
};  
  
  
/* ============================  
   ADULT CAREER OPTIONS (18+)  
============================ */  
  
function showAdultCareerOptions() {  
    let html = `  
      <button onclick="chooseUniversity()">Go to University</button>  
      <button onclick="chooseEntrepreneur()">Become Entrepreneur</button>  
      <button onclick="chooseLuckCareer()">Luck Career</button>  
      <button onclick="chooseMafia()">Join Mafia</button>  
      <button onclick="chooseGenericJob()">Generic Job</button>  
    `;  
    choicesDiv.innerHTML = html;  
    log("You consider your adult career path.");  
}  
  
  
/* ============================  
   UNIVERSITY PATH  
============================ */  
  
window.chooseUniversity = function() {  
  
    if (state.hasBeenToJail) {  
        log("You cannot attend college due to a criminal record.");  
        return;  
    }  
  
    const baseCost = 250000;  
    let cost = baseCost;  
    let freeChance = 0;  
  
    if (state.socialClass === "upper") freeChance = 1.0;  
    else if (state.socialClass === "middle") freeChance = 0.5;  
    else freeChance = 0.25;  
  
    if (Math.random() < freeChance) {  
        cost = 0;  
    }  
  
    if (cost > 0 && state.money < cost) {  
        log(`You were accepted, but cannot afford tuition (${moneyFmt(cost)}).`);  
        return;  
    }  
  
    state.money -= cost;  
    state.intelligence += 20;  
  
    showUniversityPicker();  
};  
  
  
function showUniversityPicker() {  
    const home = state.country;  
    let available = [];  
  
    if (state.socialClass === "upper" && home !== "America") {  
        available = [...universities[home], ...universities["America"]];  
    } else {  
        available = [...universities[home]];  
    }  
  
    let html = "";  
    for (let u of available) {  
        html += `<button onclick="finishUniversity('${u}')">${u}</button>`;  
    }  
  
    choicesDiv.innerHTML = html;  
    log("Choose a university to attend.");  
}  
  
window.finishUniversity = function(uName) {  
    state.careerType = "collegeJob";  
    state.careerName = "Unemployed Graduate";  
    state.careerTier = 0;  
  
    log(`You attended ${uName}. Intelligence increased.`);  
    appendLog("Use Career Action again to choose a job.");  
    choicesDiv.innerHTML = "";  
    updateStats();  
};  
  
  
/* ============================  
   ENTREPRENEUR  
============================ */  
  
window.chooseEntrepreneur = function() {  
    state.careerType = "entrepreneur";  
    state.careerName = "Entrepreneur";  
    state.bizIncome = 50000;  
  
    log("You start a business earning $50k/year.");  
    choicesDiv.innerHTML = "";  
    updateStats();  
};  
  
function doEntrepreneurYear() {  
  
    let income = state.bizIncome * state.currentCountryMultiplier;  
    state.money += income;  
  
    log(`Your business earns ${moneyFmt(income)}.`);  
  
    if (Math.random() < 0.10) {  
        state.bizIncome += 50000;  
        appendLog("+$50k/year business growth.");  
    }  
  
    const r = Math.random();  
  
    if (r < 0.05) {  
        state.bizIncome += 75000;  
        appendLog("Big client win! +$75k/year.");  
    }  
    else if (r < 0.10) {  
        state.bizIncome = Math.max(0, state.bizIncome - 25000);  
        appendLog("Lost a contract. -$25k/year.");  
    }  
    else if (r < 0.12) {  
        state.money += 150000;  
        appendLog("Viral moment! +$150k.");  
    }  
    else if (r < 0.125) {  
        state.money += 2000000;  
        appendLog("Equity buyout! +$2,000,000.");  
    }  
  
    updateStats();  
};  
  
  
/* ============================  
   LUCK CAREERS  
============================ */  
  
window.chooseLuckCareer = function() {  
  
    const influencer = luckCareerPool.find(x => x.name === "Influencer");  
    let others = luckCareerPool.filter(x => x.name !== "Influencer");  
  
    // Athlete rare  
    others = others.filter(x => x.name !== "Athlete" || Math.random() < 0.3);  
  
    const randomOther = randChoice(others);  
  
    choicesDiv.innerHTML =  
      `<button onclick="pickLuckCareer('Influencer')">Influencer</button>  
       <button onclick="pickLuckCareer('${randomOther.name}')">${randomOther.name}</button>`;  
  
    log("Choose your fame-based career.");  
};  
  
  
window.pickLuckCareer = function(name) {  
    const lc = luckCareerPool.find(x => x.name === name);  
  
    state.careerType = "luck";  
    state.careerName = lc.name;  
  
    state.luckInfo = {  
        entry: lc.entry,  
        breakChance: lc.breakChance,  
        star: lc.star,  
        sport: lc.sport,  
        broken: false,  
        currentSalary: lc.entry  
    };  
  
    log(`You become a ${lc.name}. Entry salary: ${moneyFmt(lc.entry)}`);  
    choicesDiv.innerHTML = "";  
    updateStats();  
};  
  
  
function doLuckCareerYear() {  
  
    const info = state.luckInfo;  
  
    if (info.sport && info.broken) {  
        if (state.age >= 45) {  
            info.currentSalary = 0;  
            appendLog(`Your ${state.careerName} career ends.`);  
        }  
        else if (state.age >= 35) {  
            info.currentSalary = Math.max(info.star * 0.3, info.currentSalary * 0.7);  
            appendLog(`Your ${state.careerName} career declines.`);  
        }  
    }  
  
    let income = info.currentSalary * state.currentCountryMultiplier;  
    state.money += income;  
  
    log(`You earned ${moneyFmt(income)} as a ${state.careerName}.`);  
  
    if (!info.broken && Math.random() < info.breakChance) {  
        info.broken = true;  
        info.currentSalary = info.star;  
        appendLog("BIG BREAK! You are now famous!");  
    }  
  
    const r = Math.random();  
    if (r < 0.05) {  
        state.money += 100000;  
        appendLog("Brand deal! +$100k.");  
    } else if (r < 0.08) {  
        info.currentSalary = Math.max(0, info.currentSalary - 50000);  
        appendLog("Career slump: -$50k/year.");  
    }  
  
    updateStats();  
};  
  
  
/* ============================  
   GENERIC JOB  
============================ */  
  
window.chooseGenericJob = function() {  
    state.careerType = "generic";  
    state.careerName = "Worker";  
    state.careerTier = 0;  
  
    log("You take a generic job.");  
    choicesDiv.innerHTML = "";  
    updateStats();  
};  
  
  
function doGenericJobYear() {  
    const basePay = 30000 + state.workEthic * 500;  
    const income = basePay * state.currentCountryMultiplier;  
  
    state.money += income;  
  
    log(`You work your job and earn ${moneyFmt(income)}.`);  
  
    if (Math.random() < 0.20) {  
        state.workEthic += 2;  
        appendLog("You impress your boss. Work Ethic +2.");  
    }  
  
    updateStats();  
};  
  
  
/* ============================  
   COLLEGE JOBS  
============================ */  
  
function doCollegeJobYear() {  
  
    if (state.hasBeenToJail) {  
        log("You cannot work a college-level job due to your criminal record.");  
        return;  
    }  
  
    let tier = collegeLadder[state.careerTier];  
    let income = tier.salary * state.currentCountryMultiplier;  
  
    state.money += income;  
  
    log(`You work as a ${tier.name} (${state.careerName}), earning ${moneyFmt(income)}.`);  
  
    if (state.careerTier < collegeLadder.length - 1 && Math.random() < 0.25) {  
        state.careerTier++;  
        appendLog(`Promotion! You are now ${collegeLadder[state.careerTier].name}.`);  
    }  
  
    updateStats();  
};  
  
  
/* ============================  
   MAFIA  
============================ */  
  
window.chooseMafia = function() {  
    state.careerType = "mafia";  
    state.careerName = mafiaLadder[0].name;  
    state.careerTier = 0;  
  
    log("You joined the mafia.");  
    choicesDiv.innerHTML = "";  
    updateStats();  
};  
  
  
function doMafiaYear() {  
  
    const tier = mafiaLadder[state.careerTier];  
  
    // Mafia always pays full salary (no multiplier)  
    state.money += tier.salary;  
  
    log(`As a ${tier.name}, you earn ${moneyFmt(tier.salary)}.`);  
  
    const guessStr = prompt("Pick a number (1–3):");  
    const guess = parseInt(guessStr);  
    const target = Math.floor(Math.random()*3)+1;  
  
    if (![1,2,3].includes(guess)) {  
        appendLog("You hesitate and miss your chance.");  
    }  
    else {  
        const diff = Math.abs(guess - target);  
  
        if (diff === 0) {  
            if (state.careerTier < mafiaLadder.length - 1) {  
                state.careerTier++;  
                appendLog(`Promotion! You are now ${mafiaLadder[state.careerTier].name}.`);  
            } else {  
                appendLog("You are already the mafia boss.");  
            }  
        }  
        else if (diff === 1) {  
            appendLog("Close call — arrested for 5 years!");  
            state.jailYears = 5;  
            state.hasBeenToJail = true;  
        }  
        else {  
            appendLog("You were killed by the mafia.");  
            state.alive = false;  
            finalizeLife();  
            return;  
        }  
    }  
  
    if (state.alive && state.jailYears === 0) processMafiaEvents();  
  
    updateStats();  
}  
  
  
function processMafiaEvents() {  
    const r = Math.random();  
  
    if (r < 0.10) {  
        state.money += 300000;  
        appendLog("You scammed a big official +$300k");  
  
    } else if (r < 0.12) {  
        state.money += 700000;  
        appendLog("Rare company scam +$700k!");  
  
    } else if (r < 0.16) {  
        state.money = Math.max(0, state.money - 20000);  
        appendLog("Shot but survived: -$20k.");  
  
    } else if (r < 0.18) {  
        state.careerTier = Math.max(0, state.careerTier - 1);  
        appendLog("Police crackdown: rank -1.");  
  
    } else if (r < 0.19) {  
  
        const t = Math.random();  
  
        if (t < 0.50) {  
            state.money = Math.max(0, state.money - 50000);  
            appendLog("Turf war: -$50k.");  
  
        } else if (t < 0.75) {  
            state.money = Math.max(0, state.money - 100000);  
            appendLog("Brutal turf war: -$100k.");  
  
        } else if (t < 0.95) {  
            appendLog("Turf war but you survive unharmed.");  
  
        } else {  
            appendLog("Killed in a turf war.");  
            state.alive = false;  
            finalizeLife();  
        }  
    }  
} /* ============================  
   PERSON MENU  
============================ */  
  
document.getElementById("personBtn").onclick = () => {  
    if (!state.alive) {  
        log("You are dead.");  
        return;  
    }  
    openPersonMenu();  
};  
  
function openPersonMenu() {  
    document.getElementById("personMenu").style.display = "block";  
  
    document.getElementById("pmName").innerText =  
        `${state.name} — Age ${state.age}`;  
  
    document.getElementById("personMenuContent").innerHTML = `  
        <p><b>Country:</b> ${state.country}</p>  
        <p><b>Class:</b> ${state.socialClass}</p>  
        <p><b>Net Worth:</b> ${moneyFmt(state.money)}</p>  
        <p><b>Career:</b> ${state.careerType ? state.careerName : "None"}</p>  
        <p><b>Status:</b> ${  
            !state.alive ? "Deceased" :  
            state.jailYears > 0 ? "In jail" : "Free"  
        }</p>  
    `;  
  
    updateEmigrateButton();  
    loadLeaderboard();  
}  
  
document.getElementById("pmCloseBtn").onclick = () => {  
    document.getElementById("personMenu").style.display = "none";  
};  
  
  
/* ============================  
   EMIGRATION (ADULT ONLY)  
============================ */  
  
function updateEmigrateButton() {  
    const btn = document.getElementById("pmEmigrateBtn");  
  
    if (state.jailYears > 0 || state.hasBeenToJail) {  
        btn.disabled = true;  
        btn.innerText = "Cannot Emigrate (Record)";  
    }  
    else if (state.money < 100000) {  
        btn.disabled = true;  
        btn.innerText = "Need $100k to Emigrate";  
    }  
    else {  
        btn.disabled = false;  
        btn.innerText = "Emigrate ($100k)";  
    }  
}  
  
  
document.getElementById("pmEmigrateBtn").onclick = () => {  
  
    if (state.money < 100000 || state.jailYears > 0 || state.hasBeenToJail)  
        return;  
  
    const destinations = Object.keys(countryMultipliers)  
        .filter(c => c !== state.country);  
  
    const newCountry = randChoice(destinations);  
  
    state.money -= 100000;  
    state.country = newCountry;  
    state.currentCountryMultiplier = countryMultipliers[newCountry];  
  
    log(`You emigrated to ${newCountry}. Salaries now use this country's multiplier.`);  
  
    document.getElementById("personMenu").style.display = "none";  
    updateStats();  
};  
  
  
/* ============================  
   JAIL: BRIBE + RIOT OPTIONS  
============================ */  
  
function jailOptions() {  
    choicesDiv.innerHTML = `  
        <button onclick="attemptBribe()">Attempt Bribe ($250k)</button>  
        <button onclick="startRiot()">Start Riot (Risky)</button>  
        <button onclick="waitInJail()">Wait Year</button>  
    `;  
    log("You are in jail. Choose your action.");  
}  
  
window.waitInJail = function() {  
    log("You wait this year in jail.");  
    choicesDiv.innerHTML = "";  
};  
  
window.attemptBribe = function() {  
  
    if (state.money < 250000) {  
        log("You cannot afford the bribe.");  
        choicesDiv.innerHTML = "";  
        return;  
    }  
  
    state.money -= 250000;  
  
    let countryBonus = 1.0;  
  
    if (["Ghana","India","China","Guatemala","Brazil","Iran","Russia","Congo"].includes(state.country))  
        countryBonus = 1.15;  
  
    let successChance = 0.75 * countryBonus;  
  
    if (Math.random() < successChance) {  
        state.jailYears = 0;  
        log("Your bribe succeeded. You are released.");  
    } else {  
        state.jailYears += 10;  
        log("Bribe FAILED. Your sentence increases by 10 years.");  
    }  
  
    choicesDiv.innerHTML = "";  
    updateStats();  
};  
  
window.startRiot = function() {  
    const r = Math.random();  
  
    if (r < 0.40) {  
        state.jailYears = 0;  
        log("The riot succeeds! You escape prison.");  
  
    } else if (r < 0.80) {  
        state.jailYears += 3;  
        log("Riot fails. +3 extra years.");  
  
    } else {  
        state.alive = false;  
        log("You were shot during the riot.");  
        finalizeLife();  
        return;  
    }  
  
    choicesDiv.innerHTML = "";  
    updateStats();  
};  
  
  
/* ============================  
   RUN CAREER YEAR  
============================ */  
  
function runCareerYear() {  
  
    if (!state.alive) return;  
  
    if (state.jailYears > 0) {  
        jailOptions();  
        return;  
    }  
  
    if (state.careerType === "collegeJob") doCollegeJobYear();  
    else if (state.careerType === "entrepreneur") doEntrepreneurYear();  
    else if (state.careerType === "luck") doLuckCareerYear();  
    else if (state.careerType === "mafia") doMafiaYear();  
    else if (state.careerType === "generic") doGenericJobYear();  
}  
  
  
/* ============================  
   FORFEIT LIFE  
============================ */  
  
document.getElementById("pmForfeitBtn").onclick = () => {  
    state.alive = false;  
    log("You ended your life early.");  
    finalizeLife();  
};  
  
  
/* ============================  
   LEADERBOARD (TOP 10)  
============================ */  
  
function loadLeaderboard() {  
  
    let board = JSON.parse(localStorage.getItem("lifeLeaderboard") || "[]");  
    let html = "";  
  
    if (board.length === 0) {  
        html = "<p>No entries yet.</p>";  
    }  
    else {  
        board.slice(0,10).forEach((e,i) => {  
            html += `<p><b>${i+1}.</b> ${e.name} — ${moneyFmt(e.money)} — Age ${e.age} — ${e.country}</p>`;  
        });  
    }  
  
    document.getElementById("leaderboardEntries").innerHTML = html;  
}  
  
  
function saveLeaderboardEntry() {  
  
    let board = JSON.parse(localStorage.getItem("lifeLeaderboard") || "[]");  
  
    board.push({  
        name: state.name,  
        age: state.age,  
        money: state.money,  
        country: state.country,  
        career: state.careerName  
    });  
  
    board.sort((a,b) => b.money - a.money);  
  
    localStorage.setItem("lifeLeaderboard", JSON.stringify(board));  
}  
  
  
/* ============================  
   FINALIZE LIFE (death/forfeit)  
============================ */  
  
function finalizeLife() {  
  
    saveLeaderboardEntry();  
  
    eventLog.innerHTML += "<br><br><b>Your life is over.</b>";  
  
    choicesDiv.innerHTML = `  
        <button onclick="playAgain()">Play Again</button>  
    `;  
}  
  
window.playAgain = function() {  
    location.reload();  
};  
  
  
</script>  
</body>  
</html>  
