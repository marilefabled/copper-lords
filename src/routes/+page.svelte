
<script lang="ts">
    import { onMount } from 'svelte';
    import { fade, fly, slide, scale } from 'svelte/transition';
    import { gameState, gameEvents, initGame, stepGame, updateGrifterSetting, moveGrifter, bribeGrifter, buyItem, hireGrifter } from '$lib/stores/game';
    import Portrait from '$lib/components/Portrait.svelte';
    import { audio } from '$lib/utils/audio';

    let phase: 'splash' | 'title' | 'playing' | 'gameover' = $state('splash');
    let loading = $state(false);
    let autoStep = $state(false);
    let autoStepInterval: any;
    let screenShake = $state(false);
    let coinFlash = $state(false);
    let ticking = $state(false);
    let activeTab: 'grifters' | 'shop' | 'log' = $state('grifters');
    let shopSubTab: 'hire' | 'items' = $state('hire');
    let selectedGrifterForItem = $state<number | null>(null);

    let splashLine1 = $state(false);
    let splashLine2 = $state(false);
    let splashLine3 = $state(false);
    let splashLine4 = $state(false);
    let splashFading = $state(false);

    function handleFolderWheel(event: WheelEvent) {
        const el = event.currentTarget as HTMLElement | null;
        if (!el) return;

        const atTop = el.scrollTop <= 0;
        const atBottom = Math.ceil(el.scrollTop + el.clientHeight) >= el.scrollHeight;
        const scrollingUp = event.deltaY < 0;
        const scrollingDown = event.deltaY > 0;

        // If the inner panel can't scroll further, continue scrolling the page.
        if ((scrollingUp && atTop) || (scrollingDown && atBottom)) {
            window.scrollBy({ top: event.deltaY, behavior: 'auto' });
        }
    }

    onMount(() => {
        const root = document.documentElement;
        const body = document.body;
        const prev = {
            rootOverflowY: root.style.overflowY,
            rootOverscroll: root.style.overscrollBehaviorY,
            bodyOverflowY: body.style.overflowY,
            bodyOverscroll: body.style.overscrollBehaviorY,
            bodyPosition: body.style.position
        };

        // Itch wraps games in an iframe, so make vertical scrolling explicit.
        root.style.overflowY = 'auto';
        root.style.overscrollBehaviorY = 'auto';
        body.style.overflowY = 'auto';
        body.style.overscrollBehaviorY = 'auto';
        body.style.position = 'relative';

        setTimeout(() => { if (phase === 'splash') splashLine1 = true; }, 400);
        setTimeout(() => { if (phase === 'splash') splashLine2 = true; }, 1400);
        setTimeout(() => { if (phase === 'splash') splashLine3 = true; }, 2400);
        setTimeout(() => { if (phase === 'splash') splashLine4 = true; }, 3400);
        setTimeout(() => {
            if (phase !== 'splash') return;
            splashFading = true;
            setTimeout(() => { if (phase === 'splash') phase = 'title'; }, 500);
        }, 5200);

        return () => {
            root.style.overflowY = prev.rootOverflowY;
            root.style.overscrollBehaviorY = prev.rootOverscroll;
            body.style.overflowY = prev.bodyOverflowY;
            body.style.overscrollBehaviorY = prev.bodyOverscroll;
            body.style.position = prev.bodyPosition;
        };
    });

    function skipSplash() {
        splashFading = true;
        setTimeout(() => { if (phase === 'splash') phase = 'title'; }, 300);
    }

    async function startGame() {
        audio.init();
        loading = true;
        await initGame();
        loading = false;
        phase = 'playing';
    }

    function toggleAutoStep() {
        audio.init();
        autoStep = !autoStep;
        if (autoStep) {
            autoStepInterval = setInterval(handleStep, 1200);
        } else {
            clearInterval(autoStepInterval);
        }
    }

    async function handleStep() {
        if (ticking) return;
        ticking = true;
        try {
            audio.init();
            const prevCoins = $gameState?.coins ?? 0;
            const prevEventCount = $gameEvents.length;
            await stepGame();

            if ($gameState?.game_over) {
                autoStep = false;
                clearInterval(autoStepInterval);
                phase = 'gameover';
                if ($gameState.win) audio.playWin();
                else audio.playLose();
                return;
            }

            const evts = $gameEvents;
            let hasArrest = false;
            let hasEvent = false;
            let netPositive = false;
            for (let i = prevEventCount; i < evts.length; i++) {
                const e = evts[i];
                if (!e) continue;
                if (e.name === 'ARREST') hasArrest = true;
                if (e.name === 'EVENT') hasEvent = true;
                if (e.name === 'DAY_SUMMARY' && e.data?.net > 0) netPositive = true;
            }
            if (hasArrest) { audio.playArrest(); triggerShake(); }
            else if (hasEvent) audio.playEvent();
            else if (netPositive) audio.playCoin(true);
            else audio.playCoin(false);

            if ($gameState && $gameState.coins !== prevCoins) {
                coinFlash = true;
                setTimeout(() => coinFlash = false, 300);
            }
        } finally {
            ticking = false;
        }
    }

    function triggerShake() {
        screenShake = true;
        setTimeout(() => screenShake = false, 400);
    }

    function handleSettingChange(grifterId: number, key: string, value: number) {
        updateGrifterSetting(grifterId, key, value);
    }

    async function handleMove(grifterId: number, districtId: string) {
        audio.init();
        await moveGrifter(grifterId, districtId);
    }

    async function handleBribe(grifterId: number) {
        audio.init();
        const result = await bribeGrifter(grifterId);
        if (result.success) {
            audio.playBribe();
        }
    }

    async function handleBuyItemFromMarket(itemId: string, grifterId: number) {
        audio.init();
        const ok = await buyItem(itemId, grifterId);
        if (ok) {
            audio.playBuy();
        }
    }

    async function handleHire(hireIndex: number) {
        audio.init();
        const ok = await hireGrifter(hireIndex);
        if (ok) audio.playHire();
    }

    function getBribeCost(grifter: any): number {
        const base = 60;
        return base + ((grifter.arrests || 0) * 30);
    }

    function formatEvent(event: any): string {
        if (!event?.data) return '';
        const d = event.data;
        switch (event.name) {
            case 'DAY_SUMMARY': {
                const net = d.net >= 0 ? `+${d.net}c` : `${d.net}c`;
                const sus = d.suspicion_delta > 0 ? ` | sus +${d.suspicion_delta}%` : '';
                return `${d.grifter} in ${d.district}: ${d.wins}W/${d.losses}L (${net})${sus}`;
            }
            case 'ARREST': return `${d.grifter} ARRESTED in ${d.district}!`;
            case 'RELEASED': return `${d.grifter} released from jail`;
            case 'EVENT': return `${d.title}: ${d.text}`;
            case 'BRIBE': return `${d.grifter} bribed out for ${d.cost}c`;
            case 'HIRED': return `${d.grifter} hired for ${d.cost}c`;
            case 'ITEM_BOUGHT': return `${d.grifter} equipped ${d.item}`;
            case 'GRIFTER_MOVED': return `${d.grifter} moved to ${d.to}`;
            case 'SUSPICION_SPIKE': return `${d.grifter}: suspicion spiked +${d.amount}%!`;
            default: return JSON.stringify(d);
        }
    }

    async function restart() {
        phase = 'title';
        gameEvents.set([]);
        autoStep = false;
        clearInterval(autoStepInterval);
    }
</script>

<svelte:head>
    <title>Copper & Coppers</title>
</svelte:head>

<div class="crt">
<div class="scanlines"></div>
<div class="app" class:shake={screenShake}>

{#if phase === 'splash'}
    <div class="splash-screen" class:splash-fading={splashFading} onclick={skipSplash} role="button" tabindex="0">
        <div class="splash-glow"></div>
        <div class="splash-brand">
            {#if splashLine1}
                <p class="splash-studio" class:splash-visible={splashLine1}>adarkfable</p>
            {/if}
            {#if splashLine2}
                <p class="splash-or" class:splash-visible={splashLine2}>or</p>
            {/if}
            {#if splashLine3}
                <p class="splash-tale" class:splash-visible={splashLine3}>a cautionary tale</p>
            {/if}
            {#if splashLine4}
                <div class="splash-divider" class:splash-visible={splashLine4}></div>
                <p class="splash-presents" class:splash-visible={splashLine4}>presents</p>
            {/if}
        </div>
    </div>

{:else if phase === 'title'}
    <div class="title-screen" in:fade={{ duration: 600 }}>
        <div class="title-bg">
            <h1 class="game-title">C<span class="title-coin">
                <svg viewBox="0 0 100 100">
                    <circle cx="50" cy="50" r="45" fill="#b8860b" stroke="#8b4513" stroke-width="2" />
                    <circle cx="50" cy="50" r="38" fill="none" stroke="#daa520" stroke-width="1" stroke-dasharray="2 2" />
                    <path d="M 40,35 Q 45,25 55,35 L 55,65 Q 45,75 40,65 Z" fill="#daa520" />
                    <path d="M 55,45 L 65,50 L 55,55" fill="#daa520" />
                    <text x="50" y="82" font-size="12" text-anchor="middle" fill="#8b4513" font-family="serif" font-weight="bold">1880</text>
                </svg>
            </span>PPER &<br/>COPPERS</h1>
            
            {#if loading}
                <div class="loading-text" in:fade>Waking the syndicate...</div>
            {:else}
                <div class="start-btn-wrap">
                    <button class="start-btn" onclick={startGame} in:scale={{ duration: 300, delay: 400 }}>
                        BEGIN
                    </button>
                </div>
            {/if}
        </div>
    </div>

{:else if phase === 'gameover'}
    <div class="gameover-screen" in:fade={{ duration: 800 }}>
        <div class="gameover-content">
            <div class="gameover-icon">{$gameState?.win ? '&#x2655;' : '&#x2617;'}</div>
            <h1 class="gameover-title">{$gameState?.win ? 'VICTORY' : 'DOWNFALL'}</h1>
            <p class="gameover-reason">{$gameState?.game_over_reason}</p>
            <div class="gameover-stats">
                <div class="stat-block">
                    <span class="stat-val">{$gameState?.coins}</span>
                    <span class="stat-label">Copper</span>
                </div>
                <div class="stat-block">
                    <span class="stat-val">{$gameState?.day}</span>
                    <span class="stat-label">Days</span>
                </div>
                <div class="stat-block">
                    <span class="stat-val">{$gameState?.grifters?.length || 0}</span>
                    <span class="stat-label">Grifters</span>
                </div>
            </div>
            <button class="start-btn" onclick={restart}>PLAY AGAIN</button>
        </div>
    </div>

{:else if $gameState}
    <header in:fly={{ y: -30, duration: 400 }}>
        <div class="header-left">
            <button class="action-btn tick-btn" onclick={handleStep} disabled={autoStep || ticking}>
                <span class="btn-icon">🪙</span> TICK
            </button>
            <button class="action-btn auto-btn" class:active={autoStep} onclick={toggleAutoStep}>
                {autoStep ? 'STOP' : 'AUTO'}
            </button>
        </div>
        <div class="header-center">
            <div class="logo">COPPER & COPPERS</div>
            <div class="day-badge">LOG: DAY {$gameState.day}</div>
        </div>
        <div class="header-right">
            <div class="treasury-pile" class:flash={coinFlash}>
                <div class="coin-shimmer">
                    <div class="coin-face">🪙</div>
                </div>
                <div class="stash-details">
                    <span class="coin-value">{$gameState.coins}</span>
                    <span class="coin-label">COINS AMASSED</span>
                </div>
                <div class="stash-target">GOAL: {$gameState.win_target} 🪙</div>
            </div>
        </div>
    </header>

    <div class="game-layout">
        <aside class="districts-sidebar">
            <h2 class="sidebar-title">THE CITY</h2>
            <div class="district-list">
                {#each $gameState.districts as district}
                    <div class="district-brief">
                        <div class="district-header">
                            <span class="district-name">{district.name}</span>
                            <span class="district-heat" title="Heat">{district.heat}% 🔥</span>
                        </div>
                        <div class="district-stats-grid">
                            <span title="Wealth">💰 {district.wealth}</span>
                            <span title="Law">⚖️ {district.law}</span>
                            <span title="NPC Skill">🧠 {Math.round(district.skill_avg * 10) / 10}</span>
                        </div>
                        <div class="heat-bar-mini">
                            <div class="heat-fill" style="width: {district.heat}%; opacity: {0.4 + district.heat * 0.006}"></div>
                        </div>
                    </div>
                {/each}
            </div>
        </aside>

        <div class="main-workspace">
            <nav class="folder-tabs">
                <button class="folder-tab" class:active={activeTab === 'grifters'} onclick={() => activeTab = 'grifters'}>
                    PERSONNEL ({$gameState.grifters.length})
                </button>
                <button class="folder-tab" class:active={activeTab === 'shop'} onclick={() => activeTab = 'shop'}>
                    BLACK MARKET
                </button>
                <button class="folder-tab" class:active={activeTab === 'log'} onclick={() => activeTab = 'log'}>
                    REPORTS
                </button>
            </nav>

            <main class="folder-content" onwheel={handleFolderWheel}>
                {#if activeTab === 'grifters'}
                    <div class="dossier-grid" in:fade={{ duration: 200 }}>
                        {#each $gameState.grifters as grifter (grifter.id)}
                            <div class="dossier-card {grifter.status}" in:fly={{ y: 15, duration: 300 }}>
                                <div class="dossier-paper">
                                    <div class="paper-edge"></div>
                                    <div class="paper-content">
                                        <div class="dossier-top">
                                            <div class="portrait-box">
                                                <Portrait id={grifter.id} status={grifter.status} />
                                                {#if grifter.status === 'jailed'}
                                                    <div class="status-stamp arrest-stamp" in:scale={{duration: 200, start: 2}}>ARRESTED</div>
                                                {/if}
                                                {#if grifter.fatigue > 0.8}
                                                    <div class="status-stamp fatigue-stamp">EXHAUSTED</div>
                                                {/if}
                                            </div>
                                            <div class="dossier-header">
                                                <div class="dossier-id">REF: #00{grifter.id}</div>
                                                <h3 class="grifter-name">{grifter.name}</h3>
                                                <div class="stat-badge-row">
                                                    <span class="stat-pill">SLT {grifter.stats.sleight}</span>
                                                    <span class="stat-pill">NRV {grifter.stats.nerve}</span>
                                                    <span class="stat-pill">RD {grifter.stats.read}</span>
                                                </div>
                                            </div>
                                        </div>

                                        <div class="dossier-traits">
                                            {#each grifter.traits || [] as trait}
                                                <span class="dossier-trait" title={trait.desc}>{trait.name}</span>
                                            {/each}
                                            {#each grifter.items || [] as item}
                                                <span class="dossier-item" title={item.name}>{item.name}</span>
                                            {/each}
                                        </div>

                                        <div class="dossier-vitals">
                                            <div class="vital-row">
                                                <span class="vital-lbl">FATIGUE</span>
                                                <div class="vital-meter"><div class="vital-fill fatigue" style="width: {grifter.fatigue * 100}%"></div></div>
                                                <span class="vital-val">{Math.round(grifter.fatigue * 100)}%</span>
                                            </div>
                                            <div class="vital-row">
                                                <span class="vital-lbl">SUSPICION</span>
                                                <div class="vital-meter"><div class="vital-fill suspicion" style="width: {grifter.suspicion * 100}%"></div></div>
                                                <span class="vital-val">{Math.round(grifter.suspicion * 100)}%</span>
                                            </div>
                                        </div>

                                        {#if grifter.status === 'active'}
                                            <div class="dossier-controls" transition:slide={{ duration: 200 }}>
                                                <div class="assignment-row">
                                                    <span class="field-label">ASSIGNMENT:</span>
                                                    <select value={grifter.location_id} onchange={(e) => handleMove(grifter.id, e.currentTarget.value)}>
                                                        {#each $gameState.districts as d}
                                                            <option value={d.id}>{d.name}</option>
                                                        {/each}
                                                    </select>
                                                </div>
                                                <div class="dial-row">
                                                    <div class="dial">
                                                        <span class="dial-lbl">CHEAT: {Math.round(grifter.settings.cheat * 100)}%</span>
                                                        <input type="range" min="0" max="1" step="0.05" value={grifter.settings.cheat}
                                                            oninput={(e) => handleSettingChange(grifter.id, 'cheat', parseFloat(e.currentTarget.value))} />
                                                    </div>
                                                    <div class="dial">
                                                        <span class="dial-lbl">HOURS: {Math.round(grifter.settings.hours * 100)}%</span>
                                                        <input type="range" min="0" max="1" step="0.05" value={grifter.settings.hours}
                                                            oninput={(e) => handleSettingChange(grifter.id, 'hours', parseFloat(e.currentTarget.value))} />
                                                    </div>
                                                </div>
                                            </div>
                                        {:else if grifter.status === 'jailed'}
                                            <div class="bribe-action" transition:slide={{ duration: 200 }}>
                                                <p class="bribe-note">Pending Release (Sus: {Math.round(grifter.suspicion * 100)}%)</p>
                                                <button class="bribe-btn-thematic" onclick={() => handleBribe(grifter.id)}
                                                    disabled={($gameState?.coins ?? 0) < getBribeCost(grifter)}>
                                                    AUTHORIZE BRIBE ({getBribeCost(grifter)}c)
                                                </button>
                                            </div>
                                        {/if}

                                        <div class="dossier-footer">
                                            <span>EARNED: {grifter.lifetime_coins || 0}c</span>
                                            <span>ARRESTS: {grifter.arrests || 0}</span>
                                            {#if grifter.status === 'active'}
                                                <span class="win-chance-pill">EST. WIN: {Math.round((grifter.win_rate || 0) * 100)}%</span>
                                            {/if}
                                        </div>
                                    </div>
                                </div>
                            </div>
                        {/each}
                    </div>

                {:else if activeTab === 'shop'}
                    <div class="shop-workspace" in:fade={{ duration: 200 }}>
                        <div class="shop-nav">
                            <button class="shop-tab-btn" class:active={shopSubTab === 'hire'} onclick={() => shopSubTab = 'hire'}>NEW RECRUITS</button>
                            <button class="shop-tab-btn" class:active={shopSubTab === 'items'} onclick={() => shopSubTab = 'items'}>GEAR & TOOLS</button>
                        </div>

                        {#if shopSubTab === 'hire'}
                            <div class="recruitment-list">
                                {#each $gameState.shop.hire_pool as hire}
                                    <div class="recruitment-card" class:hired={hire.hired}>
                                        <div class="recruitment-info">
                                            <div class="recruitment-header">
                                                <h4>{hire.name}</h4>
                                                <span class="recruit-trait">{hire.trait?.name || '—'}</span>
                                            </div>
                                            <div class="recruit-stats">
                                                SLT {hire.stats.sleight} &middot; NRV {hire.stats.nerve} &middot; RD {hire.stats.read}
                                            </div>
                                            <p class="recruit-desc">{hire.trait?.desc || ''}</p>
                                        </div>
                                        <div class="recruitment-action">
                                            {#if hire.hired}
                                                <div class="signed-stamp">SIGNED</div>
                                            {:else}
                                                {@const canAfford = ($gameState?.coins ?? 0) >= hire.cost}
                                                <button class="hire-btn-thematic" onclick={() => handleHire(hire.index)} disabled={!canAfford}>
                                                    HIRE ({hire.cost}c)
                                                </button>
                                                {#if !canAfford}
                                                    <div class="insufficient">Need {hire.cost - ($gameState?.coins ?? 0)} more</div>
                                                {/if}
                                            {/if}
                                        </div>
                                    </div>
                                {/each}
                            </div>
                        {:else}
                            <div class="equipment-grid">
                                {#each $gameState.shop.items as item}
                                    <div class="equipment-card" class:sold={item.sold}>
                                        <div class="eq-header">
                                            <h4>{item.name}</h4>
                                            <span class="eq-cost">{item.cost}c</span>
                                        </div>
                                        <p class="eq-desc">{item.desc}</p>
                                        {#if item.sold}
                                            <div class="eq-sold">ACQUIRED</div>
                                        {:else}
                                            {@const canAfford = ($gameState?.coins ?? 0) >= item.cost}
                                            <div class="eq-assign">
                                                <span class="assign-lbl">EQUIP TO:</span>
                                                <div class="assign-btns">
                                                    {#each ($gameState.grifters || []).filter((g: any) => g.status === 'active') as g}
                                                        <button class="assign-btn" onclick={() => handleBuyItemFromMarket(item.id, g.id)} disabled={!canAfford}>
                                                            {g.name}
                                                        </button>
                                                    {/each}
                                                </div>
                                            </div>
                                        {/if}
                                    </div>
                                {/each}
                            </div>
                        {/if}
                    </div>

                {:else if activeTab === 'log'}
                    <div class="report-log" in:fade={{ duration: 200 }}>
                        <div class="log-header">FIELD REPORTS & INTELLIGENCE</div>
                        <div class="log-entries">
                            {#each $gameEvents.slice().reverse() as event, i}
                                <div class="report-entry {event.name?.toLowerCase()}" in:fly={{ x: -20, duration: 300 }}>
                                    <div class="report-time">DAY {$gameState.day} &middot; REF: {event.name}</div>
                                    <div class="report-text">{formatEvent(event)}</div>
                                    {#if (event.name === 'DAY_SUMMARY' || event.name === 'COIN_FLIP') && event.data?.flavor}
                                        <div class="report-flavor">"{event.data.flavor}"</div>
                                    {/if}
                                </div>
                            {/each}
                        </div>
                    </div>
                {/if}
            </main>
        </div>
    </div>
{/if}

</div>
</div>

<style>
    :global(html), :global(body) {
        margin: 0;
        padding: 0;
        height: auto !important;
        min-height: 100% !important;
        overflow-x: hidden !important;
        overflow-y: auto !important;
        overscroll-behavior-y: auto;
    }
    :global(body) {
        background: #0a0a0c;
        background-image: radial-gradient(circle at 50% 50%, #1a1a22 0%, #0a0a0c 100%);
        color: #d2c5a2;
        font-family: 'Libre Baskerville', serif;
        line-height: 1.6;
        position: relative;
        overflow-x: hidden;
        -webkit-overflow-scrolling: touch;
    }

    h1, h2, h3, .logo { font-family: 'IM Fell English', serif; font-weight: normal; }
    .dossier-id, .stat-pill, .vital-lbl, .vital-val, .field-label, .dial-lbl, .report-time, .action-btn { 
        font-family: 'Special Elite', cursive; 
    }

    .splash-screen {
        position: fixed; inset: 0; background: #000;
        display: flex; align-items: center; justify-content: center;
        z-index: 1000; cursor: pointer; transition: opacity 0.6s ease-out;
    }
    .splash-fading { opacity: 0; }
    .splash-glow {
        position: absolute; width: 400px; height: 400px;
        background: radial-gradient(circle, rgba(210, 197, 162, 0.05) 0%, transparent 70%);
        animation: splashBreathe 5s ease-in-out infinite;
    }
    @keyframes splashBreathe { 0%, 100% { opacity: 0.4; } 50% { opacity: 1; } }
    .splash-brand { text-align: center; color: #d2c5a2; }
    .splash-studio { font-size: 42px; letter-spacing: 12px; margin: 0; text-transform: lowercase; }
    .splash-visible { opacity: 1; transform: translateY(0); }

    header {
        display: flex; align-items: center; justify-content: space-between;
        padding: 20px 40px; background: #1a1a1a;
        background-image: linear-gradient(180deg, #2a2a2a 0%, #1a1a1a 100%);
        border-bottom: 4px solid #b8860b;
        box-shadow: 0 10px 30px rgba(0,0,0,0.8);
        position: relative; z-index: 50;
    }
    .header-left, .header-right { flex: 1; display: flex; align-items: center; }
    .header-center { flex: 1.5; text-align: center; }
    .logo { 
        font-size: 32px; color: #daa520; letter-spacing: 8px; margin: 0;
        text-shadow: 2px 2px 4px rgba(0,0,0,0.5), 0 0 20px rgba(218, 165, 32, 0.2);
    }
    .day-badge { font-size: 14px; color: #888; font-style: italic; letter-spacing: 2px; }

    .treasury-pile {
        display: flex; align-items: center; gap: 20px;
        background: rgba(0,0,0,0.4); padding: 10px 25px;
        border: 1px solid #b8860b44; border-radius: 2px;
    }
    .coin-shimmer {
        width: 40px; height: 40px;
        position: relative;
        display: flex; align-items: center; justify-content: center;
        filter: drop-shadow(0 0 15px #daa52066);
        animation: coinFloat 3s ease-in-out infinite;
    }
    @keyframes coinFloat {
        0%, 100% { transform: translateY(0); }
        50% { transform: translateY(-3px); }
    }
    .coin-face {
        font-size: 32px;
        transform: rotateY(0);
        animation: coinFlipSpin 4s linear infinite;
    }
    @keyframes coinFlipSpin {
        0% { transform: rotateY(0); }
        45% { transform: rotateY(0); }
        50% { transform: rotateY(180deg); }
        95% { transform: rotateY(180deg); }
        100% { transform: rotateY(360deg); }
    }
    .coin-value { font-size: 28px; color: #daa520; font-weight: bold; line-height: 1; }
    .coin-label { font-size: 10px; color: #777; letter-spacing: 2px; }

    .action-btn {
        background: #2a2a2a; color: #aaa; border: 1px solid #444;
        padding: 10px 20px; cursor: pointer; transition: all 0.3s;
        box-shadow: inset 0 0 10px rgba(0,0,0,0.5);
    }
    .action-btn:hover { border-color: #daa520; color: #daa520; }
    .action-btn.active { background: #8b0000; color: #fff; border-color: #8b0000; box-shadow: 0 0 15px rgba(139, 0, 0, 0.4); }

    .game-layout {
        display: grid; grid-template-columns: 300px 1fr; gap: 40px;
        max-width: 1600px; margin: 0 auto; padding: 40px;
        align-items: start;
        min-height: calc(100vh - 140px);
    }

    .districts-sidebar {
        background: #161616; border: 1px solid #2a2a2a;
        padding: 25px; height: fit-content; box-shadow: 10px 10px 40px rgba(0,0,0,0.5);
    }
    .sidebar-title { font-size: 20px; color: #888; border-bottom: 1px solid #333; padding-bottom: 10px; margin-bottom: 25px; letter-spacing: 4px; text-align: center; }
    .district-brief { 
        padding: 15px 0; border-bottom: 1px solid #222; 
        transition: transform 0.2s; cursor: default;
    }
    .district-brief:hover { transform: translateX(5px); }
    .district-name { color: #d2c5a2; font-size: 16px; font-weight: bold; }
    .district-heat { color: #8b0000; font-family: 'Special Elite'; font-size: 12px; }
    .district-stats-grid { font-size: 13px; color: #666; margin: 10px 0; }

    .folder-tabs { display: flex; gap: -10px; padding-left: 20px; }
    .folder-tab {
        background: #2a2a2a; border: 1px solid #444; border-bottom: none;
        padding: 15px 35px; color: #777; font-size: 14px; cursor: pointer;
        border-radius: 12px 12px 0 0; position: relative;
        transition: all 0.3s; margin-right: -10px; z-index: 1;
        box-shadow: 0 -5px 15px rgba(0,0,0,0.3);
    }
    .folder-tab.active { 
        background: #d2c5a2; color: #1a1a1a; z-index: 10;
        border-color: #d2c5a2; transform: translateY(-5px);
        font-weight: bold;
    }

    .folder-content {
        background: #d2c5a2; background-image: url('https://www.transparenttextures.com/patterns/cardboard.png');
        border: 4px solid #8b7355; color: #1a1a1a; padding: 40px 40px 120px;
        min-height: 700px; border-radius: 0 10px 10px 10px;
        box-shadow: 20px 20px 60px rgba(0,0,0,0.6);
        max-height: calc(100dvh - 230px);
        overflow-y: auto;
        overscroll-behavior-y: auto;
        touch-action: pan-y;
    }

    .dossier-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(400px, 1fr)); gap: 40px; }
    .dossier-paper {
        background: #fffef0; padding: 30px; box-shadow: 2px 2px 15px rgba(0,0,0,0.2), 0 0 2px rgba(0,0,0,0.1);
        border: 1px solid #e0ddd0; position: relative;
        transform: rotate(var(--rotation, -1deg));
        transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }
    .dossier-card:nth-child(2n) .dossier-paper { --rotation: 1.2deg; }
    .dossier-card:nth-child(3n) .dossier-paper { --rotation: -0.8deg; }
    .dossier-paper:hover { transform: rotate(0) translateY(-10px) scale(1.02); z-index: 20; box-shadow: 10px 15px 30px rgba(0,0,0,0.3); }

    .paper-edge {
        position: absolute; top: 0; right: 0; width: 60px; height: 60px;
        background: linear-gradient(225deg, transparent 50%, rgba(0,0,0,0.05) 50%);
    }

    .portrait-box {
        width: 100px; background: #eee; border: 2px solid #ccc;
        padding: 5px; box-shadow: inset 0 0 10px rgba(0,0,0,0.1);
    }
    .grifter-name { font-size: 28px; margin: 0; color: #1a1a1a; border-bottom: 2px solid #1a1a1a; }
    .stat-pill { background: transparent; border: 1px solid #1a1a1a; color: #1a1a1a; padding: 2px 8px; border-radius: 0; }

    .dossier-traits { border-top: 1px dashed #aaa; padding-top: 15px; }
    .dossier-trait { 
        background: #1a1a1a; color: #d2c5a2; 
        font-family: 'Special Elite'; font-size: 11px; padding: 3px 10px;
    }

    .dossier-vitals { background: rgba(0,0,0,0.03); border: 1px solid rgba(0,0,0,0.1); border-radius: 0; }
    .vital-meter { background: #ddd; height: 6px; border-radius: 0; }
    .vital-fill.fatigue { background: #556b2f; }
    .vital-fill.suspicion { background: #8b0000; }

    .assignment-row select { 
        background: #fff; color: #1a1a1a; border: 1px solid #1a1a1a; 
        font-family: 'Special Elite'; padding: 8px; border-radius: 0;
    }
    .dial input[type="range"] { accent-color: #1a1a1a; }

    .status-stamp {
        position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%) rotate(-15deg);
        padding: 4px 8px; font-weight: 900; font-size: 12px; white-space: nowrap;
        border: 4px double currentColor; background: rgba(255,255,255,0.8);
        pointer-events: none; z-index: 10;
    }
    .arrest-stamp { color: #8b0000; transform: translate(-50%, -50%) rotate(-25deg); }
    .fatigue-stamp { color: #b8860b; transform: translate(-50%, -50%) rotate(15deg); top: 70%; font-size: 10px; }

    .title-screen { display: flex; align-items: center; justify-content: center; min-height: 100vh; text-align: center; }
    .title-bg { padding: 60px 40px; }
    .game-title {
        font-size: clamp(60px, 12vw, 120px);
        color: #daa520;
        letter-spacing: 25px;
        line-height: 1.2;
        margin: 0 0 100px 0;
        text-shadow: 0 0 40px rgba(218, 165, 32, 0.3), 0 0 80px rgba(218, 165, 32, 0.1);
        font-weight: 900;
        text-transform: uppercase;
    }
    .title-coin {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        width: 0.8em;
        height: 0.8em;
        vertical-align: middle;
        margin: 0 10px;
        animation: titleCoinSpin 6s infinite ease-in-out;
        filter: drop-shadow(0 0 20px rgba(218, 165, 32, 0.5));
    }
    .title-coin svg { width: 100%; height: 100%; }
    @keyframes titleCoinSpin {
        0%, 100% { transform: rotateY(0) scale(1); }
        50% { transform: rotateY(180deg) scale(1.1); }
    }
    .start-btn-wrap { margin-top: 40px; }
    .start-btn {
        background: transparent; color: #daa520; border: 2px solid #daa520; padding: 18px 80px;
        font-size: 20px; font-family: inherit; letter-spacing: 12px; cursor: pointer; transition: all 0.4s ease;
        text-transform: uppercase;
    }
    .start-btn:hover { background: #daa520; color: #0a0a0f; box-shadow: 0 0 50px rgba(218, 165, 32, 0.5); transform: translateY(-5px); }

    .shop-workspace { color: #1a1a1a; }
    .shop-nav { border-bottom: 2px solid #1a1a1a; margin-bottom: 40px; }
    .shop-tab-btn { background: transparent; border: none; padding: 10px 0; cursor: pointer; margin-right: 30px; color: #666; font-family: 'IM Fell English'; font-size: 24px; border-bottom: 4px solid transparent; transition: all 0.2s; }
    .shop-tab-btn.active { color: #1a1a1a; border-bottom-color: #8b0000; font-weight: bold; }

    .recruitment-card { display: flex; background: #fff; border: 1px solid #ccc; padding: 20px; justify-content: space-between; align-items: center; margin-bottom: 15px; box-shadow: 5px 5px 0 #8b7355; }
    .recruitment-card.hired { opacity: 0.5; }
    .recruitment-header h4 { margin: 0; font-size: 24px; color: #1a1a1a; }
    .recruit-trait { color: #8b0000; font-weight: bold; text-transform: uppercase; font-size: 14px; }
    .hire-btn-thematic { background: #1a1a1a; color: #d2c5a2; border: none; padding: 10px 25px; font-family: 'Special Elite'; font-weight: bold; cursor: pointer; letter-spacing: 2px; transition: all 0.2s; }
    .hire-btn-thematic:hover:not(:disabled) { background: #8b0000; color: #fff; }
    .signed-stamp { border: 3px double #555; color: #555; padding: 5px 15px; font-weight: bold; transform: rotate(-10deg); box-shadow: 0 0 10px rgba(0,0,0,0.5); }

    .equipment-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; }
    .equipment-card { background: #fff; border: 1px solid #ccc; padding: 20px; }
    .eq-header h4 { margin: 0; font-family: 'Special Elite'; color: #1a1a1a; font-size: 18px; }
    .assign-btn { background: #fff; color: #1a1a1a; border: 1px solid #1a1a1a; padding: 5px 10px; font-family: 'Special Elite'; font-size: 12px; cursor: pointer; transition: all 0.2s; margin: 2px; }
    .assign-btn:hover:not(:disabled) { background: #1a1a1a; color: #fff; }

    .report-log { background: #fdfaf0; border: 1px solid #ccc; padding: 30px; color: #1a1a1a; }
    .log-header { font-family: 'Special Elite'; font-size: 18px; border-bottom: 2px solid #1a1a1a; margin-bottom: 20px; padding-bottom: 10px; }
    .report-entry { border-left: 4px solid #1a1a1a; padding-left: 20px; margin-bottom: 20px; padding-bottom: 10px; }
    .report-time { font-family: 'Special Elite'; font-size: 12px; color: #888; text-transform: uppercase; margin-bottom: 5px; }
    .report-text { font-size: 16px; font-weight: bold; }
    .report-flavor { font-family: 'IM Fell English'; font-style: italic; font-size: 18px; color: #444; margin-top: 5px; }
    .report-entry.arrest { border-left-color: #8b0000; background: rgba(139, 0, 0, 0.05); }
    .report-entry.event { border-left-color: #b8860b; }

    .scanlines { opacity: 0.25; mix-blend-mode: overlay; pointer-events: none; position: fixed; inset: 0; z-index: 9999; background: repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0, 0, 0, 0.08) 2px, rgba(0, 0, 0, 0.08) 4px); }

    .crt { position: relative; height: auto !important; min-height: 100% !important; overflow: visible !important; display: block !important; }
    .app { padding-bottom: 200px; height: auto !important; min-height: 100% !important; overflow: visible !important; display: block !important; }

    @media (max-width: 1100px) {
        .game-layout { grid-template-columns: 1fr; }
        .districts-sidebar { position: static; order: 2; }
        .main-workspace { order: 1; }
        .game-layout { min-height: auto; }
        .folder-content { max-height: none; overflow: visible; }
    }
</style>
