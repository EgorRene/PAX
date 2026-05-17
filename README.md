# PAX
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title> RENE HISTORIA — Geopolitical Sandbox</title>
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
        }

        body {
            background: #0a0c12;
            font-family: 'Courier New', 'Fira Code', monospace;
            margin: 0;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        /* main container */
        .game-container {
            max-width: 1400px;
            width: 100%;
            background: #0f111a;
            border: 1px solid #2a2e3f;
            border-radius: 20px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.6);
            overflow: hidden;
            backdrop-filter: blur(1px);
        }

        /* header */
        .game-header {
            background: #05070c;
            padding: 14px 24px;
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            flex-wrap: wrap;
            border-bottom: 1px solid #2a2e3f;
        }
        .title {
            font-size: 1.6rem;
            font-weight: bold;
            letter-spacing: 2px;
            background: linear-gradient(135deg, #d4af7a, #b58b4b);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        .turn-indicator {
            background: #1e212e;
            padding: 6px 14px;
            border-radius: 40px;
            font-size: 1.2rem;
            font-weight: bold;
            color: #e4c28e;
            border: 1px solid #3e3f52;
        }
        .save-load {
            display: flex;
            gap: 10px;
        }
        button {
            background: #1a1d2b;
            border: 1px solid #3e405b;
            color: #ddd9c9;
            font-family: monospace;
            font-weight: bold;
            font-size: 0.8rem;
            padding: 6px 12px;
            border-radius: 28px;
            cursor: pointer;
            transition: 0.15s;
        }
        button:hover {
            background: #2a2e42;
            border-color: #c6aa6f;
            color: #f5e7c8;
        }
        .main-panel {
            display: flex;
            flex-wrap: wrap;
        }

        /* map panel */
        .map-panel {
            flex: 2;
            min-width: 380px;
            padding: 20px;
            border-right: 1px solid #1f2330;
        }
        .map-grid {
            background: #080b12;
            border-radius: 18px;
            padding: 12px;
            border: 1px solid #252a3a;
        }
        .province-grid {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            gap: 10px;
            margin-top: 12px;
        }
        .province-card {
            background: #121520;
            border: 1px solid #2a2f40;
            border-radius: 14px;
            padding: 8px 4px;
            text-align: center;
            cursor: pointer;
            transition: 0.07s linear;
            font-size: 0.75rem;
            font-weight: bold;
            color: #bfc2d1;
        }
        .province-card.selected {
            border: 2px solid #e2b870;
            background: #1c2135;
            box-shadow: 0 0 6px #e2b87060;
            color: #ffeaaf;
        }
        .province-card:hover {
            background: #1f253f;
            border-color: #6f6f8a;
        }
        .nation-badge {
            display: inline-block;
            width: 10px;
            height: 10px;
            border-radius: 2px;
            margin-right: 5px;
        }
        .selected-info {
            margin-top: 18px;
            background: #0c0f18;
            padding: 12px;
            border-radius: 16px;
            border-left: 3px solid #d4af7a;
        }

        /* action sidebar */
        .action-panel {
            flex: 1.2;
            min-width: 280px;
            padding: 20px;
            background: #0b0e16;
        }
        .stats-card {
            background: #10131f;
            border-radius: 20px;
            padding: 12px 16px;
            margin-bottom: 20px;
            border: 1px solid #272c3f;
        }
        .stat-row {
            display: flex;
            justify-content: space-between;
            padding: 4px 0;
            font-size: 0.85rem;
        }
        .action-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin: 20px 0;
        }
        .action-buttons button {
            flex: 1 0 auto;
            background: #13182a;
        }
        .log-box {
            background: #03050a;
            border-radius: 16px;
            padding: 10px;
            height: 200px;
            overflow-y: auto;
            font-size: 0.7rem;
            font-family: monospace;
            border: 1px solid #282e42;
            color: #b7c0d4;
        }
        .log-line {
            border-bottom: 1px solid #1e2335;
            padding: 5px 4px;
        }
        h3, h4 {
            margin: 0 0 8px 0;
            color: #ddca9a;
            letter-spacing: 1px;
            font-size: 1rem;
        }
        hr {
            border-color: #262c3e;
        }
        .relation-preview {
            font-size: 0.7rem;
            margin-top: 12px;
            color: #a9b3d1;
        }
        textarea {
            display: none;
        }
        .ai-note {
            font-size: 0.65rem;
            text-align: center;
            margin-top: 12px;
            color: #6d758f;
        }
    </style>
</head>
<body>
<div class="game-container">
    <div class="game-header">
        <div class="title">◉ PAX HISTORIA ◉</div>
        <div class="turn-indicator" id="turnCounter">MONTH 1</div>
        <div class="save-load">
            <button id="exportBtn">📤 EXPORT SAVE</button>
            <button id="importTrigger">📥 IMPORT SAVE</button>
            <input type="file" id="importFile" style="display: none;" accept=".json">
        </div>
    </div>

    <div class="main-panel">
        <!-- MAP SECTION -->
        <div class="map-panel">
            <div class="map-grid">
                <h4>🗺️ PROVINCES [click to select]</h4>
                <div id="provinceContainer" class="province-grid"></div>
                <div id="selectedProvinceInfo" class="selected-info">
                    <span style="color:#aab3d0;">⚔️ No province selected</span>
                </div>
            </div>
        </div>

        <!-- COMMAND & LOGS -->
        <div class="action-panel">
            <div id="playerNationStats" class="stats-card">
                <h4>🏛️ YOUR NATION</h4>
                <div id="statsDetail">—</div>
            </div>
            <div class="action-buttons">
                <button id="moveArmyBtn">⚔️ MOVE ARMY</button>
                <button id="buildEconomyBtn">🏭 BUILD ECONOMY (50g)</button>
                <button id="recruitBtn">🪖 RECRUIT +10 ARMY (50g)</button>
                <button id="researchBtn">🔬 RESEARCH +1 TECH (50g)</button>
                <button id="diploMenuBtn">🤝 DIPLOMACY</button>
                <button id="endTurnBtn">⏩ END TURN (PROCESS)</button>
            </div>
            <div class="stats-card">
                <h4>📜 TURN LOG</h4>
                <div id="turnLog" class="log-box"></div>
            </div>
            <div class="ai-note">AI acts after your turn | Peace/War via diplo | relation >50 for alliance</div>
        </div>
    </div>
</div>

<script>
    // --------------------------------------------------------------
    // WORLD STATE DEFINITION (30 PROVINCES, 6 NATIONS)
    // --------------------------------------------------------------
    const PROVINCES = Array.from({ length: 30 }, (_, i) => ({ id: i, name: `Prov-${i+1}`, ownerId: null }));
    // initial ownership: give provinces to 6 nations in blocks
    // nation0: prov 0-4, nation1:5-9, nation2:10-14, nation3:15-19, nation4:20-24, nation5:25-29
    for(let i=0; i<30; i++) {
        if(i<5) PROVINCES[i].ownerId = 0;
        else if(i<10) PROVINCES[i].ownerId = 1;
        else if(i<15) PROVINCES[i].ownerId = 2;
        else if(i<20) PROVINCES[i].ownerId = 3;
        else if(i<25) PROVINCES[i].ownerId = 4;
        else PROVINCES[i].ownerId = 5;
    }

    let nations = [
        { id:0, name:"Aurelia",    color:"#cb6e6e", territory:[0,1,2,3,4], armySize:120, economy:65, treasury:210, techLevel:45, playerControlled:true },
        { id:1, name:"Valdris",    color:"#6e8bcb", territory:[5,6,7,8,9], armySize:110, economy:60, treasury:195, techLevel:42, playerControlled:false },
        { id:2, name:"Korith",     color:"#6ecb6e", territory:[10,11,12,13,14], armySize:140, economy:70, treasury:230, techLevel:48, playerControlled:false },
        { id:3, name:"Solenia",    color:"#cbae6e", territory:[15,16,17,18,19], armySize:95, economy:55, treasury:180, techLevel:38, playerControlled:false },
        { id:4, name:"Nyxar",      color:"#9b6ecb", territory:[20,21,22,23,24], armySize:130, economy:62, treasury:200, techLevel:44, playerControlled:false },
        { id:5, name:"Ironhold",   color:"#6ecbcb", territory:[25,26,27,28,29], armySize:125, economy:68, treasury:215, techLevel:46, playerControlled:false }
    ];

    // relation matrix [-100..100]
    let relations = Array(6).fill().map(() => Array(6).fill(10));
    // set neutral / some variations
    for(let i=0;i<6;i++) relations[i][i]=100;
    relations[0][1] = 25; relations[1][0]=25;
    relations[0][2] = -10; relations[2][0]=-10;
    relations[3][4] = 40; relations[4][3]=40;
    relations[5][0]=15; relations[0][5]=15;

    // war state: boolean matrix at war (mutual)
    let atWar = Array(6).fill().map(() => Array(6).fill(false));
    for(let i=0;i<6;i++) atWar[i][i]=false;
    // initial rivalries: small historical tensions
    atWar[0][2]=true; atWar[2][0]=true;
    atWar[1][3]=true; atWar[3][1]=true;

    // turn & log
    let currentMonth = 1;
    let logEntries = [ "=== START OF CAMPAIGN ===", "Aurelia is player-controlled. Forge your path!" ];
    let selectedProvinceId = 0;  // default select first province
    let waitingDiploTarget = null;  // for diplo flow: {action, targetId}
    
    // helper: get territory lists from nation object
    function refreshTerritoryFromProvinces() {
        for(let n of nations) n.territory = [];
        for(let p of PROVINCES) {
            if(p.ownerId !== null) nations[p.ownerId].territory.push(p.id);
        }
    }
    refreshTerritoryFromProvinces();

    // utility: add log
    function addLog(msg) {
        logEntries.unshift(`[M${currentMonth}] ${msg}`);
        if(logEntries.length > 30) logEntries.pop();
        renderLog();
    }

    // render province grid
    function renderMap() {
        const container = document.getElementById('provinceContainer');
        if(!container) return;
        container.innerHTML = '';
        for(let prov of PROVINCES) {
            const owner = prov.ownerId !== null ? nations.find(n=>n.id===prov.ownerId) : null;
            const nationColor = owner ? owner.color : '#3a3f55';
            const card = document.createElement('div');
            card.className = `province-card ${selectedProvinceId === prov.id ? 'selected' : ''}`;
            card.innerHTML = `<div><span class="nation-badge" style="background:${nationColor};"></span>${prov.name}</div>
                              <div style="font-size:10px; margin-top:4px;">${owner ? owner.name : 'wild'}</div>`;
            card.addEventListener('click', (e) => {
                e.stopPropagation();
                selectedProvinceId = prov.id;
                renderMap();
                updateSelectedInfo();
            });
            container.appendChild(card);
        }
        updateSelectedInfo();
    }

    function updateSelectedInfo() {
        const prov = PROVINCES.find(p=>p.id===selectedProvinceId);
        if(!prov) return;
        const owner = prov.ownerId !== null ? nations.find(n=>n.id===prov.ownerId) : null;
        const ownerName = owner ? owner.name : "Unclaimed";
        const playerNation = nations.find(n=>n.playerControlled===true);
        const isOwnedByPlayer = (playerNation && prov.ownerId === playerNation.id);
        const infoDiv = document.getElementById('selectedProvinceInfo');
        infoDiv.innerHTML = `<strong>📍 ${prov.name}</strong><br>🏰 Owner: ${ownerName} ${isOwnedByPlayer ? "(YOURS)" : ""}<br>
                              ⚔️ ${owner ? `Army: ${owner.armySize.toLocaleString()}` : "No garrison"}<br>
                              💰 Economy Lv: ${owner ? owner.economy : '—'}<br>
                              ${(!isOwnedByPlayer && playerNation && prov.ownerId !==null) ? `<span style="color:#e2b870;">🔽 Click MOVE ARMY to attack/move into</span>` : ''}`;
    }

    function renderStats() {
        const player = nations.find(n=>n.playerControlled===true);
        if(!player) return;
        document.getElementById('statsDetail').innerHTML = `
            <div class="stat-row"><span>🏷️ ${player.name}</span><span style="color:#d4af7a;">💰 ${Math.floor(player.treasury)}g</span></div>
            <div class="stat-row"><span>⚔️ ARMY</span><span>${player.armySize.toLocaleString()}</span></div>
            <div class="stat-row"><span>🏭 ECONOMY</span><span>${player.economy} (→ +${(player.economy*1.5).toFixed(1)}/turn)</span></div>
            <div class="stat-row"><span>🔬 TECH</span><span>${player.techLevel}</span></div>
            <div class="stat-row"><span>🌍 TERRITORIES</span><span>${player.territory.length} provinces</span></div>
        `;
    }

    function renderLog() {
        const logDiv = document.getElementById('turnLog');
        if(logDiv) logDiv.innerHTML = logEntries.map(l=>`<div class="log-line">› ${l}</div>`).join('');
    }

    // economic growth, build actions, resolve turn economy
    function applyIncome() {
        for(let n of nations) {
            let income = n.economy * 1.5;
            n.treasury += income;
            n.treasury = Math.min(n.treasury, 3000);
        }
        addLog("📈 All nations received economy income.");
    }

    function playerBuild(actionType) {
        const player = nations.find(n=>n.playerControlled===true);
        if(!player) return false;
        const cost = 50;
        if(player.treasury < cost) { addLog(`❌ Insufficient treasury (${player.treasury}<50) for ${actionType}`); return false; }
        player.treasury -= cost;
        if(actionType === 'economy') { player.economy = Math.min(player.economy+1, 200); addLog(`🏭 +1 Economy (now ${player.economy})`); }
        else if(actionType === 'army') { player.armySize = Math.min(player.armySize+10, 500); addLog(`🪖 +10 Army (now ${player.armySize})`); }
        else if(actionType === 'tech') { player.techLevel = Math.min(player.techLevel+1, 100); addLog(`🔬 +1 Tech (now ${player.techLevel})`); }
        renderStats();
        renderMap();
        return true;
    }

    // combat resolution: attacker (nation src) moves into target province (owned by defender)
    function resolveCombat(attackerNation, targetProvince, defenderNation) {
        if(!defenderNation) {
            // unclaimed? instant take
            targetProvince.ownerId = attackerNation.id;
            refreshTerritoryFromProvinces();
            addLog(`🏁 ${attackerNation.name} occupied ${targetProvince.name} (undefended).`);
            return true;
        }
        let attackPower = attackerNation.armySize + (Math.random() * 20) + (attackerNation.techLevel/10);
        let defensePower = defenderNation.armySize + (Math.random() * 20) + (defenderNation.techLevel/10);
        if(attackPower > defensePower) {
            let lossesAtt = Math.floor(Math.random() * 30) + 10;   // 10-40
            let lossesDef = Math.floor(Math.random() * 35) + 15;
            attackerNation.armySize = Math.max(0, attackerNation.armySize - lossesAtt);
            defenderNation.armySize = Math.max(0, defenderNation.armySize - lossesDef);
            targetProvince.ownerId = attackerNation.id;
            refreshTerritoryFromProvinces();
            addLog(`⚔️ VICTORY: ${attackerNation.name} seized ${targetProvince.name}! (lost ${lossesAtt} troops, enemy lost ${lossesDef})`);
            return true;
        } else {
            let lossesAtt = Math.floor(Math.random() * 35) + 15;
            let lossesDef = Math.floor(Math.random() * 25) + 5;
            attackerNation.armySize = Math.max(0, attackerNation.armySize - lossesAtt);
            defenderNation.armySize = Math.max(0, defenderNation.armySize - lossesDef);
            addLog(`🛡️ DEFEAT: ${attackerNation.name} failed to take ${targetProvince.name} (lost ${lossesAtt}, defender lost ${lossesDef})`);
            return false;
        }
    }

    function playerMoveArmy() {
        const player = nations.find(n=>n.playerControlled===true);
        const targetProv = PROVINCES.find(p=>p.id===selectedProvinceId);
        if(!player || !targetProv) return;
        if(player.territory.includes(targetProv.id)) {
            addLog(`🚫 Cannot attack own province (${targetProv.name}). Use diplomacy or stay.`);
            return;
        }
        let defender = targetProv.ownerId !== null ? nations.find(n=>n.id===targetProv.ownerId) : null;
        // check war state
        if(defender && !atWar[player.id][defender.id]) {
            addLog(`⚜️ Cannot attack ${defender.name} without declaration of WAR. Use diplomacy menu first.`);
            return;
        }
        if(defender === null) {
            resolveCombat(player, targetProv, null);
        } else {
            resolveCombat(player, targetProv, defender);
        }
        renderStats();
        renderMap();
    }

    // diplomacy modal simulation as inline prompt
    function showDiplomacyMenu() {
        const player = nations.find(n=>n.playerControlled===true);
        let options = "Select diplomacy action:\n1. Propose Alliance\n2. Declare War\n3. Offer Peace\n4. Cancel";
        let targetList = nations.filter(n=>!n.playerControlled).map(n=>`${n.id}: ${n.name}`).join(", ");
        let choice = prompt(`🤝 DIPLOMACY\n${options}\n\nTarget nation ID (0-5) (player nation ID=${player.id})\nNations: ${targetList}`);
        if(!choice) return;
        let parts = choice.split(' ');
        let actionCode = parseInt(parts[0]);
        let targetId = parseInt(parts[1]);
        if(isNaN(targetId) || targetId===player.id || targetId<0 || targetId>5 || nations.find(n=>n.id===targetId)?.playerControlled) {
            addLog("Diplomacy: invalid target.");
            return;
        }
        let targetNation = nations.find(n=>n.id===targetId);
        if(!targetNation) return;
        let currentRel = relations[player.id][targetNation.id];
        if(actionCode===1) { // alliance
            if(currentRel > 50 && !atWar[player.id][targetNation.id]) {
                addLog(`🤝 ${player.name} and ${targetNation.name} formed an ALLIANCE!`);
                relations[player.id][targetNation.id] = Math.min(relations[player.id][targetNation.id]+30, 100);
                relations[targetNation.id][player.id] = relations[player.id][targetNation.id];
            } else {
                addLog(`💔 Alliance refused: relation ${currentRel} ≤ 50 or at war.`);
            }
        } else if(actionCode===2) { // declare war
            if(!atWar[player.id][targetNation.id]) {
                atWar[player.id][targetNation.id] = true;
                atWar[targetNation.id][player.id] = true;
                relations[player.id][targetNation.id] = Math.max(-80, relations[player.id][targetNation.id]-45);
                relations[targetNation.id][player.id] = relations[player.id][targetNation.id];
                addLog(`🔥 WAR! ${player.name} declared war on ${targetNation.name}.`);
            } else addLog(`Already at war.`);
        } else if(actionCode===3) { // peace
            if(atWar[player.id][targetNation.id]) {
                atWar[player.id][targetNation.id] = false;
                atWar[targetNation.id][player.id] = false;
                relations[player.id][targetNation.id] = Math.min(relations[player.id][targetNation.id]+30, 60);
                relations[targetNation.id][player.id] = relations[player.id][targetNation.id];
                addLog(`🕊️ Peace treaty signed between ${player.name} and ${targetNation.name}.`);
            } else addLog(`Not at war.`);
        }
        renderStats();
    }

    // simple AI turn
    function runAI() {
        for(let nation of nations) {
            if(nation.playerControlled) continue;
            // AI: economy growth already handled, but AI builds if treasury>100 random
            if(nation.treasury >= 60 && Math.random()<0.35) {
                let choice = Math.floor(Math.random()*3);
                if(choice===0 && nation.economy<180) { nation.treasury-=50; nation.economy+=1; addLog(`🤖 ${nation.name} invested in economy → +1 eco.`);}
                else if(choice===1 && nation.armySize<450) { nation.treasury-=50; nation.armySize = Math.min(500, nation.armySize+10); addLog(`🤖 ${nation.name} recruited troops +10.`);}
                else if(choice===2 && nation.techLevel<95) { nation.treasury-=50; nation.techLevel+=1; addLog(`🤖 ${nation.name} advanced tech +1.`);}
            }
            // AI aggression: find border province from enemy, pick random war target if at war & attack
            let enemies = nations.filter(en=>atWar[nation.id][en.id] === true);
            if(enemies.length>0 && nation.armySize>30) {
                let targetEnemy = enemies[Math.floor(Math.random()*enemies.length)];
                let borderingProv = PROVINCES.filter(p=>p.ownerId===targetEnemy.id && (nation.territory.some(t=>Math.abs(t-p.id)<=4 || true))); // simplified neighbor proximity
                if(borderingProv.length===0) borderingProv = PROVINCES.filter(p=>p.ownerId===targetEnemy.id);
                if(borderingProv.length>0) {
                    let prov = borderingProv[0];
                    let defender = nations.find(n=>n.id===prov.ownerId);
                    addLog(`⚔️ ${nation.name} attacks ${prov.name} (${defender.name})`);
                    resolveCombat(nation, prov, defender);
                }
            }
        }
        refreshTerritoryFromProvinces();
        renderMap();
        renderStats();
    }

    // end turn sequence
    function endTurn() {
        const player = nations.find(n=>n.playerControlled===true);
        if(!player) return;
        addLog(`--- END OF MONTH ${currentMonth} ---`);
        applyIncome();
        runAI();         // AI moves & possible combats after player
        currentMonth++;
        document.getElementById('turnCounter').innerHTML = `MONTH ${currentMonth}`;
        renderStats();
        renderMap();
        addLog(`📆 Turn ${currentMonth-1} concluded. New month begins.`);
        // small relation shift
        for(let i=0;i<6;i++) for(let j=0;j<6;j++) if(i!==j && Math.random()<0.2) relations[i][j] = Math.min(100, Math.max(-100, relations[i][j]+(Math.random()*8-4)));
    }

    // Save / Load
    function exportGame() {
        const saveData = {
            provinces: PROVINCES,
            nations: nations,
            relations: relations,
            atWar: atWar,
            currentMonth: currentMonth,
            logEntries: logEntries,
            selectedProvinceId: selectedProvinceId
        };
        const jsonStr = JSON.stringify(saveData);
        navigator.clipboard.writeText(jsonStr).then(()=>addLog("💾 Game saved to clipboard (JSON). Share file!")).catch(()=>addLog("❌ Copy failed"));
    }
    function importGameFromFile(file) {
        const reader = new FileReader();
        reader.onload = (e) => {
            try {
                const data = JSON.parse(e.target.result);
                if(data.provinces && data.nations && data.relations && data.atWar) {
                    PROVINCES.length=0; data.provinces.forEach(p=>PROVINCES.push(p));
                    nations.length=0; data.nations.forEach(n=>nations.push(n));
                    relations = data.relations; atWar = data.atWar;
                    currentMonth = data.currentMonth || 1;
                    logEntries = data.logEntries || ["Game loaded"];
                    selectedProvinceId = data.selectedProvinceId || 0;
                    refreshTerritoryFromProvinces();
                    renderMap(); renderStats(); renderLog();
                    document.getElementById('turnCounter').innerHTML = `MONTH ${currentMonth}`;
                    addLog("✅ Save imported successfully. Multiplayer ready.");
                } else throw new Error("Invalid format");
            } catch(err) { addLog("❌ Corrupted save file."); }
        };
        reader.readAsText(file);
    }
    
    // event binding
    document.getElementById('moveArmyBtn').onclick = () => playerMoveArmy();
    document.getElementById('buildEconomyBtn').onclick = () => playerBuild('economy');
    document.getElementById('recruitBtn').onclick = () => playerBuild('army');
    document.getElementById('researchBtn').onclick = () => playerBuild('tech');
    document.getElementById('diploMenuBtn').onclick = () => showDiplomacyMenu();
    document.getElementById('endTurnBtn').onclick = () => endTurn();
    document.getElementById('exportBtn').onclick = () => exportGame();
    document.getElementById('importTrigger').onclick = () => document.getElementById('importFile').click();
    document.getElementById('importFile').onchange = (e) => { if(e.target.files[0]) importGameFromFile(e.target.files[0]); e.target.value=''; };
    
    // initial render
    renderMap();
    renderStats();
    renderLog();
    updateSelectedInfo();
</script>
</body>
</html>
