# Career graph in 3D

An interactive 3D knowledge graph of Vipul Suresh's career, built from the resume. It looks like Obsidian's graph view, but in 3D. Roles, organizations, programs, projects, education and skills are glowing nodes. **The straight-line distance between two nodes reflects how correlated they are.**

- Live version: https://vipulvs91.github.io/projects/experience-graph/
- Stack: one self-contained HTML file. Vanilla JS and Canvas 2D, no libraries. The only external request is the Hanken Grotesk font from Google Fonts.
- To run it, save the code block at the end as `index.html` and open it in a browser.

## Features

- **3D layout by correlation.** Similar nodes sit close together and unrelated ones sit far apart.
- **Trackball rotation.** Dragging turns the graph along your drag direction, around the axis perpendicular to it, with momentum when you release. It rotates slowly by itself when idle (there's a toggle for this).
- **Pan and zoom.** Right-drag or shift-drag pans. Scroll wheel or pinch zooms. Arrow keys rotate, +/- zoom, and Esc closes the panel.
- **Click a node** to fly the camera to it and open a details panel. The panel shows dates, resume bullets, the **8 most correlated nodes with % bars**, and linked nodes grouped by type. Every entry in the panel is clickable, so you can jump from node to node.
- **Hover** shows a tooltip, highlights direct links, and draws dashed lines to highly correlated nodes that aren't directly linked.
- **Filter chips** by node type, plus a **search** box that matches labels, bullets and places. When the search matches only one node, the camera jumps to it.
- **Visual depth cues:** glow sprites, depth fog (far nodes fade), perspective scaling, back-to-front painting, nodes near the camera fade out, and an x/y/z axis gizmo in the corner.
- Mobile layout: the panel becomes a bottom sheet. Reduced-motion preference turns off auto-rotate.

## Data model

All the content lives in two structures at the top of the script:

- `T`: node types, each with a colour and a display name. The types are `person`, `role`, `org`, `work` (programs & wins), `project`, `edu` and `skill`.
- `N`: node rows of the form `[id, type, label, when, where, bullets[]]`. Skills only need `[id, 'skill', label]`.
- `E`: edges, written as `"a b"` pairs separated by `|` or newlines.

How the edges are organized: person → roles, education and personal projects. Role → organization. Role → programs. Programs, roles and projects → skills and tools. Course projects → the MS degree.

To adapt it for someone else, replace `N` and `E`. Everything else is computed from them.

## How correlation and distance work

1. **Neighbourhood profile.** Each node gets a vector over all nodes. It has 1 for itself and 1 for each direct neighbour. On top of that, each neighbour adds its own neighbours at 0.5 / sqrt(degree of that neighbour). This dampens big hubs.
2. **Correlation** = cosine similarity of two profiles, from 0 to 1. Nodes that share many neighbours score high.
3. **Target distance** `D(i,j) = 30 + 330 × (1 − correlation)`.
4. **3D layout by stress minimisation.** Nodes start at seeded-random positions inside a sphere. Then 260 rounds of stochastic gradient descent pull each pair towards its target distance. Each pair's step is weighted by 1/D², with a step size that decays exponentially over the rounds (Zheng, Pawar & Goodman's SGD method for graph drawing). The seed is fixed, so the layout is the same on every load.
5. The positions are centred on their centroid. The camera orbits that centre, or a selected node.

## Rendering and camera notes

- The camera has a 3×3 rotation matrix `R`. Each drag applies a Rodrigues rotation in view space, around the axis `(-dy, dx, 0)`, so rotation always follows the drag direction with no gimbal lock.
- Perspective projection: `scale = focal / (cameraDistance − z)`, where `cameraDistance = 2.6 × layoutRadius / zoom`.
- Panning converts the screen delta into world space with `Rᵀ`.
- Glow sprites are pre-rendered once per type onto offscreen canvases and drawn with `drawImage`.

## Ideas for next steps

- Swap Canvas 2D for Three.js / WebGL if you want real lighting or more than about 500 nodes.
- Weight the edges, for example by time spent or impact, and use those weights in the profile vectors.
- Add a timeline axis: pin one axis to the dates so the layout shows your career over time.
- Embed the graph in the portfolio site (vipulvs91.github.io) as its own page.

## Full source (`index.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Vipul Suresh experience graph</title>
<meta name="claude:search" content="An interactive 3D knowledge graph of one person's career, built from their resume. Roles, companies, programs, projects, education and skills float as glowing nodes in space, placed so that related items sit close together. Drag to rotate in any direction, zoom, filter, search, and click a node to see its details and its most correlated nodes, like an Obsidian graph view in 3D.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Hanken+Grotesk:wght@300;400;600;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#0f0f14;--panel:#1b1b22;--line:#2d2d37;--ink:#ececf2;--dim:#9b9bab;--acc:#a68bff}
*{box-sizing:border-box;min-width:0}
html,body{height:100%}
body{margin:0;background:radial-gradient(ellipse at 50% 55%,#1d1c28 0%,#121218 55%,#0b0b0f 100%) fixed;color:var(--ink);font:16px/1.55 "Hanken Grotesk",system-ui,sans-serif;overflow:hidden}
#g{position:fixed;inset:0;width:100%;height:100%;display:block;cursor:grab;touch-action:none}
#g.drag{cursor:grabbing}
header{position:fixed;top:0;left:0;padding:16px 20px;pointer-events:none;display:flex;flex-direction:column;gap:10px;max-width:min(760px,100%)}
header>*{pointer-events:auto}
h1{margin:0;font-weight:300;font-size:clamp(28px,4.4vw,44px);line-height:1.05;pointer-events:none}
h1 b{font-weight:700}
.sub{margin:0;color:var(--dim);font-size:15px;max-width:560px;pointer-events:none}
.bar{display:flex;flex-wrap:wrap;gap:6px;align-items:center}
.chip,.btn{font:inherit;font-size:14px;color:var(--ink);background:rgba(27,27,34,.82);border:1px solid var(--line);border-radius:999px;padding:6px 12px 6px 10px;min-height:36px;display:inline-flex;align-items:center;gap:7px;cursor:pointer;backdrop-filter:blur(4px)}
.btn{border-radius:10px;padding:6px 12px}
.chip i{width:10px;height:10px;border-radius:50%;display:inline-block;box-shadow:0 0 8px currentColor}
.chip[aria-pressed=false]{opacity:.38}
.btn[aria-pressed=true]{border-color:var(--acc);color:#fff;background:rgba(166,139,255,.18)}
:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
input[type=search]{font:inherit;font-size:16px;color:var(--ink);background:rgba(27,27,34,.88);border:1px solid var(--line);border-radius:10px;padding:8px 12px;width:260px;min-height:40px}
input::placeholder{color:var(--dim)}
#panel{position:fixed;top:16px;right:16px;bottom:16px;width:min(380px,calc(100% - 32px));background:rgba(27,27,34,.95);border:1px solid var(--line);border-radius:14px;padding:22px 22px 18px;overflow:auto;transform:translateX(calc(100% + 24px));transition:transform .25s ease;backdrop-filter:blur(8px)}
#panel.open{transform:none}
#panel .t{font-size:13px;color:var(--dim);display:flex;align-items:center;gap:8px}
#panel .t i{width:10px;height:10px;border-radius:50%}
#panel h2{margin:6px 0 2px;font-size:26px;line-height:1.15;font-weight:700;padding-right:30px}
#panel .m{color:var(--dim);font-size:15px;margin:0 0 12px}
#panel ul{padding-left:18px;margin:0 0 14px}
#panel li{margin:0 0 8px;font-size:15px}
#panel h3{font-size:13px;color:var(--dim);font-weight:600;margin:16px 0 8px}
.corr{display:flex;flex-direction:column;gap:4px}
.corr button{font:inherit;font-size:14px;color:var(--ink);background:transparent;border:0;border-radius:8px;padding:4px 6px;display:grid;grid-template-columns:minmax(0,1fr) 90px 38px;gap:10px;align-items:center;text-align:left;cursor:pointer;min-height:32px}
.corr button:hover{background:var(--line)}
.corr span:first-child{white-space:nowrap;overflow:hidden;text-overflow:ellipsis;display:flex;align-items:center;gap:7px}
.corr span:first-child i{flex:none;width:8px;height:8px;border-radius:50%}
.corr .b{height:6px;border-radius:3px;background:var(--line);overflow:hidden}
.corr .b b{display:block;height:100%;border-radius:3px}
.corr .p{font-size:13px;color:var(--dim);text-align:right}
.links{display:flex;flex-wrap:wrap;gap:6px}
.links button{font:inherit;font-size:13px;color:var(--ink);background:transparent;border:1px solid var(--line);border-radius:999px;padding:5px 10px;cursor:pointer;display:inline-flex;align-items:center;gap:6px;min-height:32px}
.links button i{width:8px;height:8px;border-radius:50%}
.links button:hover{border-color:var(--dim)}
#x{position:absolute;top:10px;right:10px;width:40px;height:40px;border:0;border-radius:10px;background:transparent;color:var(--dim);font-size:24px;cursor:pointer}
#x:hover{color:var(--ink);background:var(--line)}
footer{position:fixed;left:20px;bottom:14px;right:20px;color:var(--dim);font-size:13px;pointer-events:none;display:flex;gap:8px;flex-wrap:wrap;align-items:center}
footer button{pointer-events:auto}
#tip{position:fixed;pointer-events:none;background:rgba(27,27,34,.95);border:1px solid var(--line);border-radius:8px;padding:6px 10px;font-size:13px;opacity:0;transition:opacity .12s;max-width:260px}
@media(max-width:700px){
 header{padding:12px 14px}
 input[type=search]{width:100%}
 #panel{top:auto;left:8px;right:8px;bottom:8px;width:auto;max-height:58vh;transform:translateY(calc(100% + 24px))}
 footer .hint{display:none}
 footer{left:14px}
}
@media(prefers-reduced-motion:reduce){#panel,#tip{transition:none}}
</style>
</head>
<body>
<canvas id="g" aria-label="3D career graph"></canvas>
<header>
 <h1><b>Vipul Suresh</b>, in 3D</h1>
 <p class="sub">Every role, program, project and skill from the resume. The closer two nodes sit, the more they share.</p>
 <div class="bar" id="chips"></div>
 <div class="bar">
  <input id="q" type="search" placeholder="Search a skill, company, project…" autocomplete="off">
 </div>
</header>
<aside id="panel" aria-live="polite"><button id="x" aria-label="Close">×</button><div id="pc"></div></aside>
<div id="tip"></div>
<footer><button class="btn" id="reset">Recenter</button><button class="btn" id="spin" aria-pressed="true">Auto-rotate</button><span class="hint">Drag to rotate · right-drag or shift-drag to pan · scroll to zoom · click a node</span></footer>
<script>
{
const T={
 person:{c:'#ffffff',n:'Person'},
 role:{c:'#7aa7ff',n:'Roles'},
 org:{c:'#f2c14e',n:'Organizations'},
 work:{c:'#ff7a93',n:'Programs & wins'},
 project:{c:'#4fd1c5',n:'Projects'},
 edu:{c:'#c39bff',n:'Education'},
 skill:{c:'#9a9aa6',n:'Skills & tools'}
};
// [id,type,label,when,where,bullets]
const N=[
['me','person','Vipul Suresh','Program Manager · 7+ yrs','St. Petersburg, FL',['Program Manager with 4+ years of technical program leadership on PTC\'s SaaS platform.','Focus: stakeholder management, cloud operations, disaster recovery, incident management, security & compliance, SDLC transformation and automation.','Well versed in AI: ML, neural networks and deep learning.','Certified Scrum Product Owner (CSPO), through Nov 2028.']],
// orgs
['ptc','org','PTC Inc.','Jul 2022 – Nov 2026','St. Petersburg, FL (Remote)',['SaaS platform. Program Manager for 4+ years.']],
['neu','org','Northeastern University','Sep 2019 – Dec 2021','Boston, MA',['MS Industrial Engineering, Graduate TA, and co-founder of the Lean Endeavors Club.']],
['mata','org','Mata Inventive','Feb 2021 – Aug 2021','San Diego, CA (Remote)',['Industry 4.0 / manufacturing AI startup.']],
['amzn','org','Amazon','Dec 2016 – Jun 2019','Bangalore, India',['Transaction risk and fraud investigations, two levels.']],
['se','org','Schneider Electric','Nov 2014 – Mar 2015','Bangalore, India',['Manufacturing process improvement internship.']],
['nie','org','The National Institute of Engineering','Sep 2012 – May 2016','Mysore, India',['BE Industrial & Production Engineering, Student Council President.','Member of SAE Baja; captain of the swim and archery teams.']],
// roles
['r_pm','role','Program Manager','Jul 2022 – Nov 2026','PTC Inc.',['Led 8 technical programs across the PTC SaaS platform with sponsors in Product, Engineering, UX, Security, Compliance, Ops, QA, Finance and IT.','Set goals, prioritized deliverables and drove execution.']],
['r_ta','role','Graduate Teaching Assistant','Sep 2021 – Dec 2021','Northeastern University',['Mentored 29 students on coursework and projects for IE7615 Neural Networks & Deep Learning.']],
['r_mata','role','AI Product Development Engineer Co-op','Feb 2021 – Aug 2021','Mata Inventive',['User research to find manufacturing inefficiencies; Industry 4.0 strategies to lift operational KPIs.','Built edge data acquisition (DAQ) streaming process data for real-time analytics; monitored quality KPIs in Power BI.','ML models on historical and simulated data predicting injection-molding throughput with up to 86% accuracy.']],
['r_sis','role','Senior Investigations Specialist (L4)','Oct 2018 – Jun 2019','Amazon',['SME on data annotation workflow design for manual defect mitigation, cutting the false positive rate by 12%.','Ran resource allocation across workflows with 2 to 12 hour SLAs to keep order approvals on time.']],
['r_tri','role','Transaction Risk Investigator (L3)','Dec 2016 – Sep 2018','Amazon',['SME on SOP amendments, QA and KPI drives, cutting a process KPI by 250 basis points.','Pattern analysis over 70K+ buyer accounts to catch payment fraud: $300K saved.','Root-cause deep dives that reported $60K of Fraud AI false positives to the Risk Mining team.']],
['r_se','role','Process Improvement Intern','Nov 2014 – Mar 2015','Schneider Electric',['Diagnosed material-flow bottlenecks; Value Stream Map changes raised daily output 4%.','Work-study and ergonomics Gemba walks, projecting a 17% cut in takt time.']],
['r_lean','role','Co-founder & Vice President, Lean Endeavors Club','Apr 2020 – Nov 2021','Northeastern University',['Organized 6 Lean workshops and webinars with industry leaders for 110+ student members.']],
['r_sc','role','President & Student Coordinator, Student Council','May 2015 – May 2016','NIE',['Led 31 leaders across 14 committees to run a 3-day techno-cultural event with 8K+ attendees.']],
// education
['e_ms','edu','MS Industrial Engineering','Sep 2019 – Dec 2021','Northeastern University · GPA 3.71',['Courses: Product/Project Management, Digital Product Development, Data Mining, Database Management for Analytics.']],
['e_be','edu','BE Industrial & Production Engineering','Sep 2012 – May 2016','NIE Mysore · GPA 8.67/10',['Extracurricular: SAE Baja, captain of swim and archery.']],
['cspo','edu','Certified Scrum Product Owner','Through Nov 2028','Scrum Alliance',['CSPO certification.']],
// PTC work
['w_dr','work','Platform disaster recovery','PTC','9 service and product teams',['Recovery strategies, service dependency analysis, runbooks, ownership and RTO/RPO targets.','Validated through annual DR drills.']],
['w_aa','work','Active-active failover PoC','PTC','Multi-region',['Initiated a multi-region active-active failover proof of concept against a 99.5% SLA.','Production RTO projected within 4 hours.']],
['w_inc','work','Incident management redesign','PTC','Discovery → postmortem',['Rebuilt the workflow and playbooks end to end with PagerDuty, Datadog, Slack and Statuspage.','Led to a dedicated SRE team for Level 2 support; MTTR projected to drop 70%+.']],
['w_rbac','work','Product-Specific Roles migration','PTC','Platform + product teams',['Moved legacy authorization to RBAC: API/integration readiness, phased rollout, retirement of legacy access control.']],
['w_soc2','work','SOC 2 attestation','PTC','Eng · Security · Compliance',['Readiness, evidence collection and remediation planning with internal and external stakeholders.']],
['w_pen','work','Annual penetration testing','PTC','Azure infra, back end, front end, analytics',['Drove remediation of findings from API, network security and cloud configuration testing.']],
['w_risk','work','Cybersecurity risk assessments','PTC','NIST · CSA CCM · OWASP',['Periodic platform assessments to prioritize risks for remediation.']],
['w_vpat','work','WCAG 2.1 & first VPAT/ACR','PTC','Platform UI & design components',['Produced the first-ever VPAT/ACR.','Shifted validation left with Deque automated testing (~60% of defects) plus manual and screen-reader testing.']],
['w_sdlc','work','SDLC & release standardization','PTC','All dev teams',['Initiative-to-Story traceability in Jira Advanced Roadmaps and Atlassian Analytics for dependencies and release readiness.']],
['w_sos','work','Scrum of Scrums','PTC','Weekly, R&D leads + PM',['Gave VPs and Directors roadmap visibility; drove blocker and risk mitigation and accountability.']],
['w_auto','work','Ops automations','PTC','Access reviews, offboarding, SOC 2 evidence, requests',['Built with Power Automate, genAI tooling, Atlassian Automation and Slack Workflows.']],
['w_docs','work','~30 process documents','PTC','Governance',['Service/API management, incident response, change and vulnerability management, policy exceptions, access reviews.']],
// projects
['p_flood','project','Floodriskprep.com','Nov 2026 – Present','Side project',['Productized an idea addressing urban flooding risk from weather anomalies.','Production-ready service hosted in 36 hours using Claude Code.']],
['p_tennis','project','AI Tennis Simulator','Dec 2026 – Present','In development',['Physics-based tennis simulation and career game modelling footwork and body mechanics from sports-science research.','Calibrated against tour statistics, with 3D replays and coaching reports. Python + Godot.']],
['p_meds','project','MedsDeliver Database','Sep 2021 – Dec 2021','Database Mgmt for Analytics',['SQL and NoSQL databases connected to analytics front ends with Python, R and Tableau.']],
['p_one','project','OneSchool App','Sep 2020 – Dec 2020','Digital Product Development',['Led a team of 4 on a centralized education platform prototype ($40M potential market).','Personas for 3 segments, PRD and MRD, Balsamiq UI/UX mockups.']],
['p_thermal','project','Thermal image segmentation','Sep 2020 – Dec 2020','Neural Networks & Deep Learning',['Trained a UNet on IR images from the university ADAS dataset; binary cross-entropy loss 0.118.']],
['p_monday','project','The Monday','Jan 2020 – Apr 2020','Project Management',['Project plan for an AI/ML smart home assistant with a $2M budget: IDEF0, WBS, Gantt, PERT, RACI, stakeholder matrix.']],
// skills
['s_tpm','skill','Technical program management'],
['s_stake','skill','Stakeholder management'],
['s_dr','skill','Disaster recovery'],
['s_rel','skill','Reliability / SRE'],
['s_inc','skill','Incident management'],
['s_sec','skill','Security & compliance'],
['s_vuln','skill','Vulnerability management'],
['s_a11y','skill','Accessibility (WCAG)'],
['s_agile','skill','Agile · Scrum · SAFe'],
['s_sdlc','skill','SDLC'],
['s_auto','skill','Process automation'],
['s_ai','skill','AI / ML'],
['s_dl','skill','Neural networks & deep learning'],
['s_data','skill','Data analytics'],
['s_lean','skill','Lean · Six Sigma · Kaizen'],
['s_fraud','skill','Fraud & risk analysis'],
['s_prod','skill','Product management'],
['s_lead','skill','Leadership & mentoring'],
['s_iiot','skill','IIoT / Industry 4.0'],
['t_azure','skill','Microsoft Azure'],
['t_pd','skill','PagerDuty · Datadog · Statuspage'],
['t_jira','skill','Jira · Confluence · Atlassian'],
['t_pa','skill','Power Automate'],
['t_claude','skill','Claude Code & agentic AI'],
['t_py','skill','Python · R'],
['t_sql','skill','SQL & NoSQL'],
['t_bi','skill','Power BI · Tableau'],
['t_fw','skill','NIST · CSA · OWASP'],
['t_godot','skill','Godot'],
['t_bal','skill','Balsamiq']
];
const E=`me r_pm|me r_ta|me r_mata|me r_sis|me r_tri|me r_se|me r_lean|me r_sc|me e_ms|me e_be|me cspo|me p_flood|me p_tennis
r_pm ptc|r_ta neu|r_mata mata|r_sis amzn|r_tri amzn|r_se se|r_lean neu|r_sc nie|e_ms neu|e_be nie
p_meds e_ms|p_one e_ms|p_thermal e_ms|p_monday e_ms
r_pm w_dr|r_pm w_aa|r_pm w_inc|r_pm w_rbac|r_pm w_soc2|r_pm w_pen|r_pm w_risk|r_pm w_vpat|r_pm w_sdlc|r_pm w_sos|r_pm w_auto|r_pm w_docs
r_pm s_tpm|r_pm s_stake|w_sos s_stake|w_sos s_agile|w_soc2 s_stake|cspo s_agile|cspo s_prod
w_dr s_dr|w_dr s_rel|w_aa s_dr|w_aa s_rel|w_aa t_azure|w_inc s_inc|w_inc s_rel|w_inc t_pd
w_rbac s_sec|w_soc2 s_sec|w_pen s_sec|w_pen s_vuln|w_pen t_azure|w_risk s_sec|w_risk t_fw|w_risk s_vuln|w_docs s_vuln|w_docs s_inc
w_vpat s_a11y|w_vpat s_sdlc|w_sdlc s_sdlc|w_sdlc t_jira|w_sdlc s_agile|w_sos t_jira
w_auto s_auto|w_auto t_pa|w_auto t_jira|w_auto s_ai|w_auto s_sec
r_ta s_dl|r_ta s_lead|r_mata s_ai|r_mata s_iiot|r_mata t_bi|r_mata s_data|r_mata t_py|r_mata s_lean
r_sis s_fraud|r_sis s_data|r_sis s_ai|r_tri s_fraud|r_tri s_data|r_tri s_lean
r_se s_lean|r_lean s_lean|r_lean s_lead|r_sc s_lead
p_flood t_claude|p_flood s_prod|p_flood s_ai|p_tennis t_py|p_tennis t_godot|p_tennis s_ai|p_tennis t_claude
p_meds t_sql|p_meds t_py|p_meds t_bi|p_meds s_data|p_one s_prod|p_one t_bal|p_one s_lead
p_thermal s_dl|p_thermal t_py|p_monday s_tpm|p_monday s_prod|s_dl s_ai`.split(/[|\n]/).map(s=>s.trim().split(' '));


const cv=document.getElementById('g'),ctx=cv.getContext('2d');
const nodes=N.map(([id,type,label,when,where,b],i)=>({i,id,type,label,when,where,b,deg:0,nb:new Set(),p:[0,0,0]}));
const byId=Object.fromEntries(nodes.map(n=>[n.id,n]));
const links=E.filter(([a,b])=>byId[a]&&byId[b]).map(([a,b])=>{const s=byId[a],t=byId[b];s.deg++;t.deg++;s.nb.add(t);t.nb.add(s);return{s,t}});
const n=nodes.length;
nodes.forEach(o=>o.r=o.type==='person'?11:3.2+Math.sqrt(o.deg)*1.7);

// correlation: cosine similarity of neighbourhood profiles (self + direct links + half-weighted 2-hop)
const A=nodes.map(a=>{const v=new Float32Array(n);v[a.i]=1;a.nb.forEach(b=>v[b.i]=1);return v});
const V=A.map((row,i)=>{const v=new Float32Array(row);nodes[i].nb.forEach(b=>{const r=A[b.i];for(let k=0;k<n;k++)v[k]+=.5*r[k]/Math.sqrt(b.deg)});return v});
const norm=V.map(v=>Math.hypot(...v));
const S=nodes.map(()=>new Float32Array(n));
for(let i=0;i<n;i++)for(let j=i;j<n;j++){let d=0;for(let k=0;k<n;k++)d+=V[i][k]*V[j][k];const s=i===j?1:d/(norm[i]*norm[j]);S[i][j]=S[j][i]=s}
const pairs=[];for(let i=0;i<n;i++)for(let j=i+1;j<n;j++)pairs.push([i,j,S[i][j]]);
pairs.sort((a,b)=>b[2]-a[2]);

// 3D layout: stress minimisation so euclidean distance tracks (1 - correlation)
let seed=7;const rnd=()=>(seed=(seed*16807)%2147483647)/2147483647;
const D=(i,j)=>30+330*(1-S[i][j]);
nodes.forEach(o=>{const u=rnd()*2-1,t=rnd()*6.283,r=180*Math.cbrt(rnd());o.p=[r*Math.sqrt(1-u*u)*Math.cos(t),r*Math.sqrt(1-u*u)*Math.sin(t),r*u]});
{const order=pairs.map(p=>[p[0],p[1]]);let dmin=1e9,dmax=0;order.forEach(([i,j])=>{const d=D(i,j);dmin=Math.min(dmin,d);dmax=Math.max(dmax,d)});
 const it=260,emax=dmax*dmax,emin=.05*dmin*dmin,lam=Math.log(emax/emin)/(it-1);
 for(let t=0;t<it;t++){const eta=emax*Math.exp(-lam*t);
  for(let k=order.length-1;k>0;k--){const m=Math.floor(rnd()*(k+1));[order[k],order[m]]=[order[m],order[k]]}
  for(const[i,j]of order){const a=nodes[i].p,b=nodes[j].p,dx=a[0]-b[0],dy=a[1]-b[1],dz=a[2]-b[2],d=Math.hypot(dx,dy,dz)||.01,T=D(i,j),mu=Math.min(1,eta/(T*T)),r=mu*(d-T)/2/d;
   a[0]-=r*dx;a[1]-=r*dy;a[2]-=r*dz;b[0]+=r*dx;b[1]+=r*dy;b[2]+=r*dz}}
 const c=[0,0,0];nodes.forEach(o=>o.p.forEach((v,k)=>c[k]+=v/n));nodes.forEach(o=>o.p=o.p.map((v,k)=>v-c[k]));}
let rad=0;nodes.forEach(o=>rad=Math.max(rad,Math.hypot(...o.p)));

// glow sprites
const sprite={};
for(const k in T){const c=document.createElement('canvas'),z=128;c.width=c.height=z;const g=c.getContext('2d'),h=z/2;
 const gr=g.createRadialGradient(h,h,0,h,h,h);gr.addColorStop(0,T[k].c+'66');gr.addColorStop(.35,T[k].c+'22');gr.addColorStop(1,T[k].c+'00');g.fillStyle=gr;g.fillRect(0,0,z,z);
 const cr=g.createRadialGradient(h-6,h-6,1,h,h,h*.3);cr.addColorStop(0,'#ffffff');cr.addColorStop(.25,T[k].c);cr.addColorStop(1,T[k].c);g.fillStyle=cr;g.beginPath();g.arc(h,h,h*.3,0,7);g.fill();sprite[k]=c}

// camera
let W=0,H=0,dpr=1,R=[1,0,0,0,1,0,0,0,1],ctr=[0,0,0],ctrT=null,zoom=1,zoomT=1,spin=true,vel=[0,0],hover=null,sel=null,query='',lastInput=0;
const on=Object.fromEntries(Object.keys(T).map(k=>[k,true]));
const reduce=matchMedia('(prefers-reduced-motion: reduce)').matches;if(reduce)spin=false;
function rot(ax,ay,ang){const l=Math.hypot(ax,ay);if(!l||!ang)return;const x=ax/l,y=ay/l,c=Math.cos(ang),s=Math.sin(ang),t=1-c;
 const M=[t*x*x+c,t*x*y,s*y, t*x*y,t*y*y+c,-s*x, -s*y,s*x,c];const o=[];for(let i=0;i<3;i++)for(let j=0;j<3;j++)o[i*3+j]=M[i*3]*R[j]+M[i*3+1]*R[3+j]+M[i*3+2]*R[6+j];R=o}
rot(1,0,-.35);rot(0,1,.5);
function size(){dpr=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;cv.width=W*dpr;cv.height=H*dpr}
const focal=()=>Math.min(W,H)*.95;
const camD=()=>rad*2.6/zoom;
const vcx=()=>W>900&&sel?(W-400)/2:W/2,vcy=()=>W<700?H*.56:H*.55;
function proj(p){const x=p[0]-ctr[0],y=p[1]-ctr[1],z=p[2]-ctr[2];const X=R[0]*x+R[1]*y+R[2]*z,Y=R[3]*x+R[4]*y+R[5]*z,Z=R[6]*x+R[7]*y+R[8]*z;const dz=camD()-Z;if(dz<10)return null;const s=focal()/dz;return{x:vcx()+X*s,y:vcy()+Y*s,s,z:Z}}

const visible=o=>on[o.type];
const match=o=>query&&(o.label.toLowerCase().includes(query)||(o.b||[]).join(' ').toLowerCase().includes(query)||(o.where||'').toLowerCase().includes(query));
let P=[];
function draw(now){
 // motion
 const idle=now-lastInput>3500;
 if(!drag){if(Math.abs(vel[0])+Math.abs(vel[1])>.0002){rot(vel[1],vel[0],Math.hypot(...vel));vel[0]*=.94;vel[1]*=.94}else if(spin&&idle)rot(0,1,.0016)}
 if(ctrT){ctr=ctr.map((v,k)=>v+(ctrT[k]-v)*.12);if(Math.hypot(...ctr.map((v,k)=>v-ctrT[k]))<.3)ctrT=null}
 zoom+=(zoomT-zoom)*.15;
 ctx.setTransform(dpr,0,0,dpr,0,0);ctx.clearRect(0,0,W,H);
 P=nodes.map(o=>visible(o)?proj(o.p):null);
 let zmin=1e9,zmax=-1e9;P.forEach(q=>{if(q){zmin=Math.min(zmin,q.z);zmax=Math.max(zmax,q.z)}});
 const depth=z=>zmax>zmin?(z-zmin)/(zmax-zmin):1;
 const fog=z=>.18+.82*depth(z);
 const focus=hover||sel,lit=focus?new Set([focus,...focus.nb]):null;
 const hits=query?new Set(nodes.filter(match)):null;
 const dim=o=>(lit&&!lit.has(o))||(hits&&!hits.has(o)&&!(lit&&lit.has(o)));
 ctx.lineCap='round';
 // lines
 const line=(a,b,col,al,w)=>{const p=P[a.i],q=P[b.i];if(!p||!q)return;ctx.globalAlpha=al;ctx.strokeStyle=col;ctx.lineWidth=w;ctx.beginPath();ctx.moveTo(p.x,p.y);ctx.lineTo(q.x,q.y);ctx.stroke()};
 links.forEach(({s,t})=>{if(!P[s.i]||!P[t.i])return;const f=(fog(P[s.i].z)+fog(P[t.i].z))/2,hot=focus&&(s===focus||t===focus);line(s,t,hot?'#c9b8ff':'#7c7c92',(hot?.9:(lit||hits)?.06:.32)*f,hot?1.6:1)});
 if(focus){// faint dashed lines to top correlated non-neighbours
  ctx.setLineDash([3,4]);top(focus,6).forEach(([o])=>{if(!focus.nb.has(o))line(focus,o,'#c9b8ff',.45,1)});ctx.setLineDash([])}
 // nodes back-to-front
 const ord=nodes.filter(o=>P[o.i]).sort((a,b)=>P[a.i].z-P[b.i].z);
 for(const o of ord){const q=P[o.i],near=q.s>2.6?Math.max(0,1-(q.s-2.6)/1.6):1,f=fog(q.z)*near,d=dim(o),r=o.r*Math.min(q.s,2.6)*1.25,big=o===focus||(hits&&hits.has(o));
  ctx.globalAlpha=d?.1*f+.04:f;const z=r*(big?4.6:3.4);ctx.drawImage(sprite[o.type],q.x-z,q.y-z,z*2,z*2);
  if(o===sel&&near>.3){ctx.globalAlpha=1;ctx.strokeStyle='#fff';ctx.lineWidth=1.5;ctx.beginPath();ctx.arc(q.x,q.y,r*1.25+4,0,7);ctx.stroke()}}
 // labels
 ctx.textAlign='center';ctx.textBaseline='top';
 for(const o of ord){const q=P[o.i],f=fog(q.z),focusish=o===focus||(lit&&lit.has(o))||(hits&&hits.has(o));
  if(q.s>3)continue;const show=focusish||(!lit&&!hits&&(o.type==='person'||o.type==='org'||o.deg>=5||(zoom>1.6&&depth(q.z)>.45)));if(!show)continue;
  const fs=Math.max(11,Math.min(17,(o.type==='person'?15:11.5)*q.s*1.05));
  ctx.font=`${o.type==='person'||o===focus?600:400} ${fs}px "Hanken Grotesk",system-ui,sans-serif`;
  ctx.globalAlpha=dim(o)?.15:Math.max(.35,f);ctx.fillStyle='#0f0f14';const y=q.y+o.r*q.s*1.25+5;
  ctx.lineWidth=3;ctx.strokeStyle='rgba(15,15,20,.8)';ctx.strokeText(o.label,q.x,y);ctx.fillStyle=o.type==='person'?'#fff':'#dcdce6';ctx.fillText(o.label,q.x,y)}
 ctx.globalAlpha=1;gizmo();
 requestAnimationFrame(draw);
}
function gizmo(){const cx=W-56,cy=H-64,L=26;const ax=[[1,0,0,'x','#ff7a93'],[0,1,0,'y','#4fd1c5'],[0,0,1,'z','#7aa7ff']].map(([x,y,z,l,c])=>({X:R[0]*x+R[1]*y+R[2]*z,Y:R[3]*x+R[4]*y+R[5]*z,Z:R[6]*x+R[7]*y+R[8]*z,l,c})).sort((a,b)=>a.Z-b.Z);
 ctx.globalAlpha=.9;ctx.fillStyle='rgba(27,27,34,.7)';ctx.beginPath();ctx.arc(cx,cy,38,0,7);ctx.fill();ctx.font='600 11px "Hanken Grotesk",sans-serif';ctx.textAlign='center';ctx.textBaseline='middle';
 for(const a of ax){ctx.globalAlpha=.45+.55*(a.Z+1)/2;ctx.strokeStyle=a.c;ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(cx,cy);ctx.lineTo(cx+a.X*L,cy+a.Y*L);ctx.stroke();ctx.fillStyle=a.c;ctx.fillText(a.l,cx+a.X*(L+8),cy+a.Y*(L+8))}ctx.globalAlpha=1}

const top=(o,k)=>nodes.filter(m=>m!==o).map(m=>[m,S[o.i][m.i]]).sort((a,b)=>b[1]-a[1]).slice(0,k);
function pick(x,y){let best=null,bz=-1e9;nodes.forEach(o=>{const q=P[o.i];if(!q)return;const r=Math.max(o.r*q.s*1.25+3,10);if(Math.hypot(q.x-x,q.y-y)<r&&q.z>bz){bz=q.z;best=o}});return best}

const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const panel=document.getElementById('panel'),pc=document.getElementById('pc');
const dot=m=>`<i style="background:${T[m.type].c}"></i>`;
function open(o){sel=o;if(!o){panel.classList.remove('open');return}
 const groups={};[...o.nb].forEach(m=>{(groups[m.type]=groups[m.type]||[]).push(m)});
 pc.innerHTML=`<div class="t">${dot(o)}${esc(T[o.type].n.replace(/s$/,''))}</div><h2>${esc(o.label)}</h2>${o.when||o.where?`<p class="m">${esc([o.when,o.where].filter(Boolean).join(' · '))}</p>`:''}${o.b?`<ul>${o.b.map(x=>`<li>${esc(x)}</li>`).join('')}</ul>`:''}`+
 `<h3>Most correlated</h3><div class="corr">${top(o,8).map(([m,s])=>`<button data-id="${esc(m.id)}"><span>${dot(m)}${esc(m.label)}</span><span class="b"><b style="width:${Math.round(s*100)}%;background:${T[m.type].c}"></b></span><span class="p">${Math.round(s*100)}%</span></button>`).join('')}</div>`+
 Object.keys(T).filter(k=>groups[k]).map(k=>`<h3>Linked ${esc(T[k].n.toLowerCase())}</h3><div class="links">${groups[k].map(m=>`<button data-id="${esc(m.id)}">${dot(m)}${esc(m.label)}</button>`).join('')}</div>`).join('');
 panel.classList.add('open');panel.scrollTop=0;
}
function focusOn(o){open(o);ctrT=[...o.p];zoomT=Math.max(zoomT,1.3);lastInput=performance.now()}
pc.addEventListener('click',e=>{const b=e.target.closest('button[data-id]');if(!b)return;const o=byId[b.dataset.id];if(!on[o.type]){on[o.type]=true;chips()}focusOn(o)});
document.getElementById('x').onclick=()=>open(null);

// input
let drag=null;const pts=new Map(),tip=document.getElementById('tip');
cv.addEventListener('contextmenu',e=>e.preventDefault());
cv.addEventListener('pointerdown',e=>{cv.setPointerCapture(e.pointerId);pts.set(e.pointerId,[e.clientX,e.clientY]);lastInput=performance.now();vel=[0,0];
 const pan=e.button===2||e.shiftKey;
 if(pts.size===2){const[a,b]=[...pts.values()];drag={pinch:true,d:Math.hypot(a[0]-b[0],a[1]-b[1]),z:zoomT,m:[(a[0]+b[0])/2,(a[1]+b[1])/2],moved:true};return}
 drag={x:e.clientX,y:e.clientY,lx:e.clientX,ly:e.clientY,lt:performance.now(),pan,moved:false};cv.classList.add('drag');tip.style.opacity=0});
function panBy(dx,dy){const s=focal()/camD();const x=-dx/s,y=-dy/s;ctrT=null;ctr=[ctr[0]+R[0]*x+R[3]*y,ctr[1]+R[1]*x+R[4]*y,ctr[2]+R[2]*x+R[5]*y]}
cv.addEventListener('pointermove',e=>{
 if(!drag){const o=pick(e.clientX,e.clientY);if(o!==hover){hover=o;cv.style.cursor=o?'pointer':'grab'}
  if(o){tip.textContent=o.label+(o.when?' · '+o.when:'');tip.style.left=Math.min(e.clientX+14,W-270)+'px';tip.style.top=(e.clientY+14)+'px';tip.style.opacity=1}else tip.style.opacity=0;return}
 pts.set(e.pointerId,[e.clientX,e.clientY]);lastInput=performance.now();
 if(drag.pinch){if(pts.size<2)return;const[a,b]=[...pts.values()],m=[(a[0]+b[0])/2,(a[1]+b[1])/2];zoomT=Math.min(6,Math.max(.4,drag.z*Math.hypot(a[0]-b[0],a[1]-b[1])/drag.d));zoom=zoomT;panBy(m[0]-drag.m[0],m[1]-drag.m[1]);drag.m=m;return}
 const dx=e.clientX-drag.lx,dy=e.clientY-drag.ly,now=performance.now(),dt=Math.max(1,now-drag.lt);
 if(Math.hypot(e.clientX-drag.x,e.clientY-drag.y)>4)drag.moved=true;
 if(drag.pan)panBy(dx,dy);else{const k=.0065;rot(-dy,dx,Math.hypot(dx,dy)*k);vel=[dx*k*16/dt,-dy*k*16/dt]}
 drag.lx=e.clientX;drag.ly=e.clientY;drag.lt=now});
function up(e){pts.delete(e.pointerId);if(!drag)return;if(!drag.moved&&!drag.pinch){vel=[0,0];const o=pick(e.clientX,e.clientY);o?focusOn(o):open(null)}
 if(drag.pan||performance.now()-drag.lt>80)vel=[0,0];
 if(pts.size===0){drag=null;cv.classList.remove('drag')}}
cv.addEventListener('pointerup',up);cv.addEventListener('pointercancel',up);
cv.addEventListener('pointerleave',()=>{if(!drag){hover=null;tip.style.opacity=0}});
cv.addEventListener('wheel',e=>{e.preventDefault();lastInput=performance.now();zoomT=Math.min(6,Math.max(.4,zoomT*Math.exp(-e.deltaY*.0015)))},{passive:false});
addEventListener('keydown',e=>{if(e.target.tagName==='INPUT')return;const k={ArrowLeft:[0,-1],ArrowRight:[0,1],ArrowUp:[1,0],ArrowDown:[-1,0]}[e.key];
 if(k){rot(k[0],k[1],.08);lastInput=performance.now();e.preventDefault()}if(e.key==='+'||e.key==='=')zoomT=Math.min(6,zoomT*1.15);if(e.key==='-')zoomT=Math.max(.4,zoomT/1.15);if(e.key==='Escape')open(null)});

const chipBox=document.getElementById('chips');
function chips(){chipBox.innerHTML=Object.keys(T).filter(k=>k!=='person').map(k=>`<button class="chip" data-k="${k}" aria-pressed="${on[k]}" style="color:${T[k].c}"><i style="background:${T[k].c}"></i><span style="color:var(--ink)">${T[k].n}</span></button>`).join('')}
chipBox.addEventListener('click',e=>{const b=e.target.closest('.chip');if(!b)return;const k=b.dataset.k;on[k]=!on[k];if(sel&&!on[sel.type])open(null);chips()});
chips();
document.getElementById('q').addEventListener('input',e=>{query=e.target.value.trim().toLowerCase();const h=nodes.filter(match);if(h.length===1)focusOn(h[0])});
const spinB=document.getElementById('spin');spinB.setAttribute('aria-pressed',spin);spinB.onclick=()=>{spin=!spin;spinB.setAttribute('aria-pressed',spin)};
document.getElementById('reset').onclick=()=>{ctrT=[0,0,0];zoomT=1;open(null)};
addEventListener('resize',size);
size();requestAnimationFrame(draw);
}
</script>
</body>
</html>
```
