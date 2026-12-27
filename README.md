
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#f7dce8">
<title>LifeApp</title>
<style>
:root{--pink:#e9a9c3;--pale:#fff1f6;--dark:#70465b;--green:#dcebdc}
*{box-sizing:border-box}
body{margin:0;background:#fff8fb;color:#493744;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
header{background:linear-gradient(135deg,#f5d3e2,#fceaf1);padding:25px 20px 18px;text-align:center}
header h1{margin:0;color:#784b62;font-size:30px}
header p{margin:6px 0 0;color:#916d80}
nav{display:flex;overflow-x:auto;background:white;padding:10px;gap:8px;position:sticky;top:0;z-index:2;box-shadow:0 2px 8px #0000000c}
nav button{border:0;border-radius:20px;padding:10px 15px;background:#f9e7ef;color:#70465b;white-space:nowrap;font-weight:600}
nav button.active{background:#d98eaf;color:white}
main{padding:16px;max-width:700px;margin:auto}
section{display:none}
section.active{display:block}
h2{color:#80516a;font-size:22px}
h3{color:#80516a}
.card{background:white;border-radius:17px;padding:17px;margin:13px 0;box-shadow:0 3px 12px #8b526310}
input,textarea,select{width:100%;padding:12px;border:1px solid #efd4e0;border-radius:10px;margin:6px 0 12px;font:inherit;background:#fffafd;color:#493744}
textarea{min-height:75px}
button.action{background:#d98eaf;color:white;border:0;padding:12px 17px;border-radius:12px;font-weight:600;margin:4px 3px 4px 0}
button.remove{background:#f5e6ec;color:#80516a;border:0;padding:7px 10px;border-radius:9px}
.item{padding:11px 0;border-bottom:1px solid #f5e6ec;display:flex;justify-content:space-between;gap:10px;align-items:center}
.small{color:#9b7c8d;font-size:13px}
.big{font-size:30px;color:#bd7295;font-weight:700}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.grid .card{margin:0}
label{font-size:14px;color:#80516a}
</style>
</head>
<body>
<header>
<h1>🌸 LifeApp</h1>
<p>Your little space for organising life</p>
<div id="today"></div>
</header>
<nav id="nav">
<button class="active" data-tab="home">🏡 Home</button>
<button data-tab="food">🥗 Food</button>
<button data-tab="shopping">🛒 Shopping</button>
<button data-tab="calendar">📅 Calendar</button>
<button data-tab="wellbeing">🌷 Wellbeing</button>
<button data-tab="horoscope">⭐ Horoscope</button>
</nav>
<main>
<section id="home" class="active">
<h2>Welcome to your LifeApp 💗</h2>
<div class="grid">
<div class="card"><div class="small">Water today</div><div class="big" id="waterCount">0</div><button class="action" onclick="addWater()">+ Glass</button></div>
<div class="card"><div class="small">Habits completed</div><div class="big" id="habitCount">0</div><span class="small">Today's progress</span></div>
</div>
<div class="card">
<h3>✨ Today's intentions</h3>
<textarea id="intention" placeholder="What would make today a good day?"></textarea>
<button class="action" onclick="saveText('intention')">Save</button>
</div>
<div class="card">
<h3>💗 Daily habits</h3>
<div id="habitList"></div>
<input id="newHabit" placeholder="Add a habit">
<button class="action" onclick="addHabit()">Add habit</button>
</div>
<div class="card">
<h3>🌼 A little reminder</h3>
You don't have to do everything today. Small steps count.
</div>
</section>

<section id="food">
<h2>🥗 Food planner</h2>
<div class="card">
<h3>Food diary</h3>
<label>Meal</label>
<select id="mealType"><option>Breakfast</option><option>Lunch</option><option>Dinner</option><option>Snack</option></select>
<label>What did you eat?</label>
<input id="mealName" placeholder="e.g. Greek yoghurt and berries">
<button class="action" onclick="addMeal()">Add food</button>
<div id="mealList"></div>
</div>
<div class="card">
<h3>📆 Weekly meal plan</h3>
<label>Day</label>
<select id="mealDay">
<option>Monday</option><option>Tuesday</option><option>Wednesday</option>
<option>Thursday</option><option>Friday</option><option>Saturday</option><option>Sunday</option>
</select>
<label>Meal</label>
<select id="planType"><option>Breakfast</option><option>Lunch</option><option>Dinner</option><option>Snack</option></select>
<input id="planName" placeholder="What are you planning to eat?">
<button class="action" onclick="addPlan()">Add to plan</button>
<div id="planList"></div>
</div>
</section>

<section id="shopping">
<h2>🛒 Shopping list</h2>
<div class="card">
<input id="shoppingInput" placeholder="Add an item">
<select id="shoppingCategory"><option>Food</option><option>Household</option><option>Beauty</option><option>Other</option></select>
<button class="action" onclick="addShopping()">Add item</button>
<div id="shoppingList"></div>
</div>
</section>

<section id="calendar">
<h2>📅 Your calendar</h2>
<div class="card">
<label>Event</label>
<input id="eventName" placeholder="What do you have planned?">
<label>Date</label>
<input id="eventDate" type="date">
<label>Time</label>
<input id="eventTime" type="time">
<label>Reminder</label>
<select id="eventReminder"><option>At event time</option><option>15 minutes before</option><option>1 hour before</option><option>1 day before</option></select>
<button class="action" onclick="addEvent()">Save event</button>
<div id="eventList"></div>
<p class="small">You can export your events to add them to Apple Calendar.</p>
<button class="action" onclick="exportCalendar()">Export Apple Calendar file</button>
</div>
</section>

<section id="wellbeing">
<h2>🌷 Your wellbeing</h2>
<div class="card">
<h3>How are you feeling?</h3>
<select id="mood"><option>😊 Happy</option><option>😌 Calm</option><option>🥰 Grateful</option><option>😐 Okay</option><option>😔 Low</option><option>😰 Anxious</option><option>😴 Tired</option></select>
<label>Sleep last night (hours)</label>
<input id="sleep" type="number" min="0" max="24" placeholder="e.g. 8">
<label>What are you grateful for?</label>
<textarea id="gratitude" placeholder="Three little things..."></textarea>
<label>Journal</label>
<textarea id="journal" placeholder="Write whatever is on your mind..."></textarea>
<button class="action" onclick="saveWellbeing()">Save reflection</button>
</div>
<div class="card">
<h3>💧 Water tracker</h3>
<p>Glasses today: <strong id="waterText">0</strong></p>
<button class="action" onclick="addWater()">+ Add a glass</button>
<button class="remove" onclick="resetWater()">Reset today</button>
</div>
</section>

<section id="horoscope">
<h2>⭐ Your Leo corner</h2>
<div class="card">
<div class="big">♌ Leo</div>
<h3>Your daily inspiration</h3>
<p>Let yourself take up space today. Your creativity, warmth and confidence are strengths. You don't need to have everything figured out to move forward.</p>
<h3>💗 Today's affirmation</h3>
<p>I am worthy of happiness, love and good things.</p>
<h3>✨ Little challenge</h3>
<p>Do one thing today purely because it makes you happy.</p>
</div>
</section>
</main>
<script>
const defaults={habits:["Drink water","Move my body","Take some time for myself","Read something","Get outside"],water:0,waterDate:"",meals:[],plans:[],shopping:[],events:[],done:[],intention:""};
let data={...defaults,...JSON.parse(localStorage.getItem("lifeapp")||"{}")};
function save(){localStorage.setItem("lifeapp",JSON.stringify(data));}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
document.getElementById("today").textContent=new Date().toLocaleDateString("en-GB",{weekday:"long",day:"numeric",month:"long",year:"numeric"});
document.querySelectorAll("nav button").forEach(b=>b.onclick=()=>{
document.querySelectorAll("nav button,main section").forEach(x=>x.classList.remove("active"));
b.classList.add("active");document.getElementById(b.dataset.tab).classList.add("active");
});
function renderHabits(){
habitList.innerHTML=data.habits.map((h,i)=>`<div class="item"><label><input style="width:auto;margin:0 8px 0 0" type="checkbox" ${data.done.includes(i)?"checked":""} onchange="toggleHabit(${i},this.checked)">${esc(h)}</label><button class="remove" onclick="deleteHabit(${i})">×</button></div>`).join("");
habitCount.textContent=data.done.length;
}
function toggleHabit(i,v){data.done=v?[...data.done,i]:data.done.filter(x=>x!==i);save();renderHabits();}
function addHabit(){let v=newHabit.value.trim();if(v){data.habits.push(v);newHabit.value="";save();renderHabits();}}
function deleteHabit(i){data.habits.splice(i,1);data.done=data.done.filter(x=>x!==i).map(x=>x>i?x-1:x);save();renderHabits();}
function addWater(){data.water++;data.waterDate=new Date().toDateString();save();renderWater();}
function renderWater(){if(data.waterDate!==new Date().toDateString()){data.water=0;data.waterDate=new Date().toDateString();save();}waterCount.textContent=data.water;waterText.textContent=data.water;}
function resetWater(){data.water=0;save();renderWater();}
function addMeal(){if(!mealName.value.trim())return;data.meals.push({type:mealType.value,name:mealName.value});mealName.value="";save();renderMeals();}
function renderMeals(){mealList.innerHTML=data.meals.map((m,i)=>`<div class="item"><span><b>${esc(m.type)}</b> — ${esc(m.name)}</span><button class="remove" onclick="deleteMeal(${i})">×</button></div>`).join("");}
function deleteMeal(i){data.meals.splice(i,1);save();renderMeals();}
function addPlan(){if(!planName.value.trim())return;data.plans.push({day:mealDay.value,type:planType.value,name:planName.value});planName.value="";save();renderPlans();}
function renderPlans(){planList.innerHTML=data.plans.map((p,i)=>`<div class="item"><span><b>${esc(p.day)} · ${esc(p.type)}</b><br>${esc(p.name)}</span><button class="remove" onclick="deletePlan(${i})">×</button></div>`).join("");}
function deletePlan(i){data.plans.splice(i,1);save();renderPlans();}
function addShopping(){if(!shoppingInput.value.trim())return;data.shopping.push({name:shoppingInput.value,cat:shoppingCategory.value,checked:false});shoppingInput.value="";save();renderShopping();}
function renderShopping(){shoppingList.innerHTML=data.shopping.map((s,i)=>`<div class="item"><label><input style="width:auto" type="checkbox" ${s.checked?"checked":""} onchange="checkShopping(${i},this.checked)"> ${esc(s.name)} <span class="small">(${esc(s.cat)})</span></label><button class="remove" onclick="deleteShopping(${i})">×</button></div>`).join("");}
function checkShopping(i,v){data.shopping[i].checked=v;save();}
function deleteShopping(i){data.shopping.splice(i,1);save();renderShopping();}
function addEvent(){if(!eventName.value||!eventDate.value)return;data.events.push({name:eventName.value,date:eventDate.value,time:eventTime.value,reminder:eventReminder.value});eventName.value="";save();renderEvents();}
function renderEvents(){data.events.sort((a,b)=>(a.date+a.time).localeCompare(b.date+b.time));eventList.innerHTML=data.events.map((e,i)=>`<div class="item"><span><b>${esc(e.name)}</b><br>${esc(e.date)} ${esc(e.time)}<br><span class="small">Reminder: ${esc(e.reminder)}</span></span><button class="remove" onclick="deleteEvent(${i})">×</button></div>`).join("");}
function deleteEvent(i){data.events.splice(i,1);save();renderEvents();}
function exportCalendar(){
let lines=["BEGIN:VCALENDAR","VERSION:2.0","PRODID:-//LifeApp//EN"];
data.events.forEach(e=>{let dt=e.date.replaceAll("-","")+(e.time?e.time.replace(":","")+"00":"T090000");if(!dt.includes("T"))dt+="T090000";lines.push("BEGIN:VEVENT","UID:"+Date.now()+Math.random()+"@lifeapp","DTSTART:"+dt,"SUMMARY:"+e.name.replace(/[,;\\]/g,""),"END:VEVENT");});
lines.push("END:VCALENDAR");let blob=new Blob([lines.join("\r\n")],{type:"text/calendar"});let a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="LifeApp-calendar.ics";a.click();URL.revokeObjectURL(a.href);
}
function saveText(id){data[id]=document.getElementById(id).value;save();alert("Saved 💗");}
function saveWellbeing(){data.reflection={mood:mood.value,sleep:sleep.value,gratitude:gratitude.value,journal:journal.value,date:new Date().toDateString()};save();alert("Your reflection has been saved 💗");}
intention.value=data.intention||"";
renderHabits();renderWater();renderMeals();renderPlans();renderShopping();renderEvents();
</script>
</body>
</html>
