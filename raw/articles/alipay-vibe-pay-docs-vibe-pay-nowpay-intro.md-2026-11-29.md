---
source_url: https://aipay.alipay.com/docs/vibe-pay/nowpay/nowpay-intro.html
ingested: 2026-11-29
sha256: 801752fa3c656f1c0085d9a08d5736151a43e166641aa6024ba5c4181f23f523
site: aipay.alipay.com
---
<!DOCTYPE html><html lang="zh-CN" data-theme="light" data-theme-lock="light"><head>
<script>window.injectInfo = { appName: "aipay-official-site", env: "PROD" };</script><script>window.publicPath = window.__basement_public_path__ = "https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/";</script><script src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/site-theme.js"></script>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="data-aspm" content="a5486">
<meta name="data-bizType" content="common">
<script>(() => {
const baseCommand = "npx -y @alipay/alipay-aipay@latest install";
const buildCommand = function buildAipaySkillCommand(search, vid = '') {
const query = new URLSearchParams(search);
const chinfo = query.get('chinfo');
// SEM 链路后续洗数处理，暂不启用；保留原 bd_vid 取值和 vid 拼接逻辑。
// const bdVid = query.get('bd_vid');
const quote = (value) => `'${value.replace(/'/g, "'\\''")}'`;
let command = 'npx -y @alipay/alipay-aipay@latest install';
if (chinfo) command += ` --chinfo ${quote(chinfo)}`;
// if (bdVid) command += ` --vid ${quote(`BAIDU$$_${bdVid}`)}`;
if (vid) command += ` --vid ${quote(vid)}`;
return command;
};
const search = window.location.search;
window.__aipaySkillCommand = (template = baseCommand) => {
const { vid } = window.__aipayMonitorContext.getDeviceInfo();
return template.split(baseCommand).join(buildCommand(search, vid));
};
})();
(function initAipayChannelQuery() {
const url = new URL(window.location.href);
if (!url.searchParams.has('bd_vid')) return;
const chinfo = url.searchParams.get('chinfo') || '';
if (chinfo === 'bdvid' || chinfo.endsWith('_bdvid')) return;
url.searchParams.set('chinfo', chinfo ? `${chinfo}_bdvid` : 'bdvid');
window.history.replaceState(window.history.state, '', url.toString());
})();
(function initAipayMonitorContext() {
const deviceStorageKey = 'aipay:device-id';
const vidStorageKey = 'aipay:vid';
const queryVid = new URL(window.location.href).searchParams.get('vid');
const isMobile = /Android|iPhone|iPad|iPod|HarmonyOS|OpenHarmony/i.test(navigator.userAgent)
|| (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1);
let deviceIdentifiers;
let userId = '';
let yuyanMonitorPromise;
function readLocalStorage(key) {
try {
return window.localStorage.getItem(key);
} catch {
return null;
}
}
function writeLocalStorage(key, value) {
try {
window.localStorage.setItem(key, value);
} catch {
// Keep the resolved identifiers available for this document if storage is blocked.
}
}
function createDeviceId() {
if (typeof window.crypto?.randomUUID === 'function') {
return window.crypto.randomUUID();
}
if (typeof window.crypto?.getRandomValues === 'function') {
const bytes = window.crypto.getRandomValues(new Uint8Array(16));
bytes[6] = (bytes[6] & 0x0f) | 0x40;
bytes[8] = (bytes[8] & 0x3f) | 0x80;
const hex = Array.from(bytes, (byte) => byte.toString(16).padStart(2, '0')).join('');
return `${hex.slice(0, 8)}-${hex.slice(8, 12)}-${hex.slice(12, 16)}-${hex.slice(16, 20)}-${hex.slice(20)}`;
}
// This identifier is telemetry-only and is never used for authentication or authorization.
return `local-${Date.now().toString(36)}`;
}
function toAipayShortDeviceId(deviceId) {
// Keep the FNV-1a short ID compatible with previously generated Skill commands.
let hash = 0x811c9dc5;
for (let index = 0; index < deviceId.length; index += 1) {
hash = Math.imul(hash ^ deviceId.charCodeAt(index), 0x01000193) >>> 0;
}
return hash.toString(16).padStart(8, '0');
}
function getValidVid(value) {
return /^[A-Za-z0-9._~-]{1,128}$/.test(value ?? '') ? value : '';
}
function getDeviceIdentifiers() {
const sharedCookieName = {
'https://aipay.alipay.com': '__Secure-aipay-device-id',
'https://aipay-pre.alipay.com': '__Secure-aipay-pre-device-id',
}[window.location.origin];
const sharedDeviceId = sharedCookieName
? document.cookie.match(new RegExp(String.raw`(?:^|;\s*)${sharedCookieName}=([A-Za-z0-9-]{1,36})(?:;|$)`))?.[1]
: undefined;
const storedDeviceId = readLocalStorage(deviceStorageKey);
const deviceId = storedDeviceId || sharedDeviceId || createDeviceId();
if (!storedDeviceId) writeLocalStorage(deviceStorageKey, deviceId);
if (sharedCookieName && sharedDeviceId !== deviceId) {
document.cookie = `${sharedCookieName}=${encodeURIComponent(deviceId)}; Domain=alipay.com; Path=/; Max-Age=31536000; Secure; SameSite=Lax`;
}
const storedVid = readLocalStorage(vidStorageKey);
const vid = getValidVid(queryVid) || getValidVid(storedVid) || toAipayShortDeviceId(deviceId);
if (vid !== storedVid) writeLocalStorage(vidStorageKey, vid);
return { deviceId, vid };
}
function getDeviceInfo() {
deviceIdentifiers ??= getDeviceIdentifiers();
return {
...deviceIdentifiers,
deviceInfo: `${navigator.userAgent}_${window.screen.width}_${window.screen.height}`,
};
}
function getLoginForceLogExtInfo() {
return new Promise(resolve => {
const open = window.indexedDB.open('aipay:login-check');
open.onupgradeneeded = () => open.result.createObjectStore('cache');
open.onerror = () => resolve();
open.onsuccess = () => {
const db = open.result;
// A readwrite transaction keeps the timestamp check and update atomic across tabs.
const transaction = db.transaction('cache', 'readwrite');
const cache = transaction.objectStore('cache');
const lastTime = cache.get('forceLogTime');
let forceLog = false;
lastTime.onsuccess = () => {
const now = Date.now();
if (lastTime.result !== undefined && now - lastTime.result <= 5 * 60 * 1000) return;
cache.put(now, 'forceLogTime');
forceLog = true;
};
transaction.oncomplete = () => {
db.close();
resolve(forceLog ? { forceLog: 'true' } : undefined);
};
transaction.onabort = () => {
db.close();
resolve();
};
};
}).catch(() => undefined);
}
window.__aipayMonitorContext = {
getDeviceInfo,
getLoginForceLogExtInfo,
isMobile,
accountReady: Promise.resolve(),
getYuyanMonitor() {
if (typeof window.yuyanMonitor?.log === 'function') return Promise.resolve(window.yuyanMonitor);
// Page exposure and channel reporting share the same SDK load on this page.
yuyanMonitorPromise ??= (async () => {
if (typeof window.YuyanMonitor !== 'function') {
await new Promise(resolve => {
const script = document.createElement('script');
script.src = 'https://gw.alipayobjects.com/os/lib/alipay/yuyan-monitor-sdk/1.0.6/dist/index.umd.min.js';
script.crossOrigin = 'anonymous';
script.onload = script.onerror = resolve;
document.head.appendChild(script);
});
}
if (typeof window.yuyanMonitor?.log !== 'function' && typeof window.YuyanMonitor === 'function') {
window.yuyanMonitor = new window.YuyanMonitor({
yuyanId: '180020010001292425',
...window.__aipayMonitorContext.getMonitorConfig(),
});
}
return window.yuyanMonitor;
})();
return yuyanMonitorPromise;
},
setAccountInfo(accountInfo) {
const isInitialAccountInfo = window._to.mdata?.login_uid === 'init';
userId = accountInfo.isLoggedIn ? String(accountInfo.userInfo.userId || '') : '';
window._to.mdata = { ...window._to.mdata, login_uid: userId };
if (window.Tracert && window.Tracert._isInit !== true) {
window.Tracert.call('set', { mdata: window._to.mdata });
if (isInitialAccountInfo) window.Tracert.call('logPv');
}
window.yuyanMonitor?.config({ userId });
},
getMonitorConfig() {
return {
userId,
beforeLog(logItem) {
const { deviceId, deviceInfo, vid } = getDeviceInfo();
const query = Object.fromEntries(new URLSearchParams(window.location.search));
query.vid = vid;
return {
...logItem,
d17: String(isMobile),
d18: JSON.stringify(query),
d19: deviceId,
d20: deviceInfo,
};
},
};
},
};
// 雨燕平台会先注入临时对象，再用 SDK 实例替换它；每次替换都要同步配置。
let monitor = window.yuyanMonitor;
Object.defineProperty(window, 'yuyanMonitor', {
configurable: true,
enumerable: true,
get() {
return monitor;
},
set(value) {
monitor = value;
monitor?.config(window.__aipayMonitorContext.getMonitorConfig());
},
});
monitor?.config(window.__aipayMonitorContext.getMonitorConfig());
window.addEventListener('aipay-onboarding-login-success', () => {
window.yuyanMonitor?.log({
code: 1006,
msg: 'login_success',
d1: window.location.pathname,
d2: document.title,
});
});
})();</script>
<script>
window._to = {"spmAPos":"a5486","spmBPos":"b217675","bizType":"common","autoLogPv":true,"autoExpo":true,"ifRouterNeedPv":true,"expoOnce":false,"mdata":{"doc_path":"/docs/vibe-pay/nowpay/nowpay-intro.html"}};
window.__aipaySpmPageName = "开发者文档页";
window.__aipayTracertScriptUrl = "https://ur.alipay.com/tracert_a5486.js";
</script>
<script src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/spm-loader.36c04ffa6de1.js"></script>
<script src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/page-exposure.5e528c5233d0.js" defer=""></script>
<link rel="icon" href="https://i.alipayobjects.com/common/favicon/favicon.ico" sizes="any">
<meta name="theme-color" content="#1677ff">
<title>产品介绍 - 支付宝Agent支付文档</title>
<meta name="description" content="产品介绍 - 支付宝 Agent支付开发文档">
<meta name="keywords" content="支付宝Agent支付, Agent支付文档, 产品介绍 - 支付宝Agent支付文档">
<link rel="canonical" href="https://aipay.alipay.com/docs/vibe-pay/nowpay/nowpay-intro.html">
<meta name="last-modified" content="2026-11-21T09:04:15.000Z">
<link rel="alternate" type="text/plain" title="llms.txt" href="https://aipay.alipay.com/docs/llms.txt">
<link rel="ard" type="application/json" href="https://aipay.alipay.com/.well-known/ard.json">
<link rel="alternate" type="text/markdown" title="Markdown version" href="https://aipay.alipay.com/docs/vibe-pay/nowpay/nowpay-intro.md">
<link rel="stylesheet" href="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/_astro/docs-style-entry.OgOzzHci.css">

    <meta name="yuyan_id" content="180020010001292425">
    <meta name="bm_sprint_id" content="S090012039959">

    <script>
      !function(){var e=window;function n(n){if(e.g_monitor&&e.g_monitor.events){var t=e.g_monitor.events;t.length<20&&t.push(n)}}e.g_monitor=e.g_monitor||{listener:{},events:[]};var r=e.g_monitor.listener;function t(t,n){try{e.addEventListener?e.addEventListener(t,n,!0):e.attachEvent?e.attachEvent("on"+t,n):e[t]=n,r[t]=n}catch(n){console.warn("Tracert 监控事件注册失败："+t,n)}}r.error||t("error",n),r.unhandledrejection||t("unhandledrejection",n)}();
    </script>
    <script>
      (function (window, document) {
      window.yuyanCmdCache = [];
      window.yuyanMonitor = {
        config: function () {},
        logError: function () {},
        log: function () { window.yuyanCmdCache.push(arguments); }
      };
      var script = document.createElement('script');
      script.async = true;
      script.src = 'https://gw.alipayobjects.com/os/lib/alipay/yuyan-monitor-sdk/1.1.0/dist/index.umd.min.js';
      script.crossOrigin = "anonymous";
      script.onload = function () {
        if (YuyanMonitor) {
          window.yuyanMonitor = new YuyanMonitor({ yuyanId: "180020010001292425" });
          if (window.yuyanCmdCache.length) {
            for (let i = 0; i < window.yuyanCmdCache.length; i++) {
              window.yuyanMonitor.log.apply(window.yuyanMonitor, window.yuyanCmdCache[i]);
            }
            window.yuyanCmdCache.length = 0;
          }
        }
      }
      var insertAnchor = document.getElementsByTagName('script')[0];
      if (insertAnchor.parentNode) {
        insertAnchor.parentNode.insertBefore(script, insertAnchor);
      }
    })(window, window.document);
    </script>
  </head>
<body id="top" data-doc-active="docs/vibe-pay/nowpay/nowpay-intro.md" data-aspm="b217675" data-biz-type="common">
<div class="siteMenuReadingVeil" aria-hidden="true"></div>
<header class="topBar compactTopBar" data-aspm="ca125656" data-aspm-desc="AI付官网页头导航" data-aspm-expo="">
<nav class="siteMenuNav siteFrame" data-menu-no-ip="" aria-label="页面导航">
<div class="siteMenuBrand"><button class="docsSidebarToggle" type="button" data-docs-sidebar-toggle="" aria-label="打开文档目录" aria-expanded="false" aria-controls="docsSidebarDrawer"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true"><path d="M4 6h16M4 12h16M4 18h16"></path></svg></button><a class="brand" href="/#top" data-aspm-click="ca125656.da216206" data-aspm-desc="AI付官网页头导航-首页"><svg data-aipay-logo="" class="brandLogo" role="img" aria-label="支付宝 AI付" width="81.61" height="26" viewBox="0 0 473 135" fill="none" xmlns="http://www.w3.org/2000/svg">
<g clip-path="url(#aipay-logo-clip)">
<path d="M199.06 112.96C199.06 113.26 198.88 113.5 198.63 113.56C197.77 113.75 196.89 113.76 196.01 113.56C195.76 113.5 195.58 113.25 195.58 112.95V22.09C195.58 21.79 195.76 21.54 196.01 21.49C196.87 21.3 197.75 21.29 198.63 21.49C198.88 21.55 199.06 21.8 199.06 22.1V112.96Z" fill="black"></path>
<path d="M9.54 103.23C9.5 126.54 57.57 135.94 79.93 121.49C84.37 118.53 88.49 115.14 92.26 111.42C91.5 110.91 87.69 108.13 83.3 105.29C80.09 103.21 76.49 101.13 73.99 99.66C47.22 130.56 9.53 122.37 9.53 103.24L9.54 103.23Z" fill="url(#aipay-logo-0)"></path>
<path d="M130.92 21.34H87.92V1.17C87.92 0.52 87.39 0 86.74 0C69.28 0 65.46 4.3 65.46 9.92V21.34H24.63C22.2 21.34 21.13 26.99 21.13 30.97C21.13 31.63 21.64 32.18 22.3 32.18H65.45V46.46H36.86C34.42 46.46 33.35 52.28 33.36 56.13C33.36 56.77 33.89 57.3 34.53 57.3H91.96C90.79 67.55 87.99 76.64 84.09 84.5C91.14 87.83 98.2 91.4 105.63 94.68C114.3 80.74 119.6 64.76 119.7 48.83C119.7 47.53 118.66 46.47 117.36 46.47H117.24H87.93V32.19H128.6C131.03 32.19 132.1 26.77 132.1 22.56C132.1 21.9 131.59 21.35 130.93 21.35L130.92 21.34Z" fill="url(#aipay-logo-1)"></path>
<path d="M144 134.67C154.78 134.67 157.61 121.21 158.11 110.62C158.21 108.55 156.59 106.81 154.52 106.74C125.01 105.82 104.53 94.12 84.08 84.48C106.65 103.85 116.33 134.67 144.01 134.67H144Z" fill="url(#aipay-logo-2)"></path>
<path d="M9.54 103.23C9.54 93.25 20.51 86.06 33.83 86.06C47.15 86.06 61.05 91.96 74 99.66C80.17 103.32 86.25 107.39 92.27 111.43C109.42 122.92 126.06 134.09 142.67 134.66C116.01 133.69 106.28 103.55 84.07 84.5C69.3 77.54 54.55 71.64 36.41 71.64C15.03 71.63 0 85.55 0 103.23C0 105.87 2.14 108 4.77 108C7.4 108 9.54 105.86 9.54 103.23Z" fill="#0079FF"></path>
<path d="M0 103.23C0 120.69 15.38 134.67 36.42 134.67C52.94 134.67 67.65 129.68 79.91 121.5C57.5 135.9 9.54 126.52 9.54 103.23C9.54 100.59 7.4 98.46 4.77 98.46C2.14 98.46 0 100.6 0 103.23Z" fill="url(#aipay-logo-3)"></path>
<path d="M319.73 112.83L299.62 21.34H274.93L229.11 112.83H247.46L285.36 35.05L294.15 76.05H273.81L266.55 91.27H297.1L301.91 112.83H319.73Z" fill="black"></path>
<path d="M405.27 17.99H389.22C377.46 41.73 363.47 50.48 363.47 50.48C363.47 50.48 362.8 57.72 362.36 61.78C368.6 60.11 375.28 54.88 375.28 54.88L367.09 112.86H383.48L393.54 39.25C401.82 29.07 405.26 18 405.26 18L405.27 17.99Z" fill="black"></path>
<path d="M461.72 33.9L463.83 18.67H446.67L444.87 33.71L401.64 33.95L399.99 45.4H443.13L435.74 96.77C435.19 100.24 432.76 101.39 429.55 101.68C426.33 101.97 415.11 101.7 415.11 101.7L413.25 113.09H439.06C445.39 113.09 451.88 107.24 452.39 100.76L459.99 45.41H471.36L472.81 33.9H461.73H461.72Z" fill="black"></path>
<path d="M421.86 56.42H405.44L412.03 83.98H428.51L421.86 56.42Z" fill="black"></path>
<path d="M353.87 21.1H337.44L324.22 112.83H341.64L353.87 21.1Z" fill="black"></path>
</g>
<defs>
<linearGradient id="aipay-logo-0" x1="37.72" y1="130.16" x2="60" y2="91.57" gradientUnits="userSpaceOnUse">
<stop stop-color="#1677FF" stop-opacity="0.8"></stop><stop offset="0.04" stop-color="#1373FF" stop-opacity="0.82"></stop><stop offset="0.2" stop-color="#0A69FF" stop-opacity="0.9"></stop><stop offset="0.39" stop-color="#0462FF" stop-opacity="0.96"></stop><stop offset="0.61" stop-color="#015EFF" stop-opacity="0.99"></stop><stop offset="1" stop-color="#005DFF"></stop>
</linearGradient>
<linearGradient id="aipay-logo-1" x1="65.88" y1="87.66" x2="81.5" y2="-0.94" gradientUnits="userSpaceOnUse">
<stop stop-color="#005DFF"></stop><stop offset="0.08" stop-color="#0A69FF"></stop><stop offset="0.2" stop-color="#1373FF"></stop><stop offset="0.33" stop-color="#1677FF"></stop>
</linearGradient>
<linearGradient id="aipay-logo-2" x1="84.08" y1="109.58" x2="158.11" y2="109.58" gradientUnits="userSpaceOnUse">
<stop offset="0.12" stop-color="#1677FF"></stop><stop offset="0.29" stop-color="#1677FF" stop-opacity="0.85"></stop><stop offset="0.51" stop-color="#1677FF" stop-opacity="0.7"></stop><stop offset="0.7" stop-color="#1677FF" stop-opacity="0.59"></stop><stop offset="0.87" stop-color="#1677FF" stop-opacity="0.52"></stop><stop offset="1" stop-color="#1677FF" stop-opacity="0.5"></stop>
</linearGradient>
<linearGradient id="aipay-logo-3" x1="0" y1="116.56" x2="79.91" y2="116.56" gradientUnits="userSpaceOnUse">
<stop offset="0.37" stop-color="#1677FF"></stop><stop offset="0.56" stop-color="#1677FF" stop-opacity="0.8"></stop><stop offset="0.98" stop-color="#1677FF" stop-opacity="0.67"></stop>
</linearGradient>
<clipPath id="aipay-logo-clip"><rect width="472.8" height="134.67" fill="white"></rect></clipPath>
</defs>
</svg>
</a><a class="siteMenuAgentBadge docsBadge" href="/docs/overview.html" aria-label="Docs 概览"><svg class="docsWordmark" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="911" height="314" viewBox="0 0 911 314" fill="none"><path d="M107.678 -3.05176e-05C132.984 -3.05176e-05 154.933 2.96953 173.525 8.90864C192.375 14.8477 207.868 24.1438 220.005 36.7966C232.399 49.1913 241.566 65.2011 247.505 84.826C253.703 104.193 256.801 127.433 256.801 154.546C256.801 181.918 253.703 205.416 247.505 225.041C241.566 244.666 232.399 260.804 220.005 273.457C207.868 285.852 192.375 295.019 173.525 300.958C154.933 306.897 132.855 309.867 107.291 309.867H-0.000780106V-3.05176e-05H107.678ZM103.03 264.161C121.364 264.161 136.986 262.225 149.897 258.351C162.808 254.478 173.395 248.152 181.659 239.372C189.922 230.592 195.99 219.231 199.863 205.287C203.737 191.343 205.673 174.429 205.673 154.546C205.673 134.663 203.737 117.878 199.863 104.193C195.99 90.2487 189.663 79.016 180.884 70.4947C172.363 61.7151 161.259 55.3886 147.573 51.5153C133.887 47.642 117.232 45.7053 97.6072 45.7053H50.3526V264.161H103.03ZM399.419 313.74C382.892 313.74 367.915 311.416 354.488 306.768C341.06 302.378 329.569 295.535 320.015 286.239C310.719 276.685 303.489 264.678 298.325 250.217C293.16 235.757 290.578 218.714 290.578 199.089C290.578 179.464 293.16 162.551 298.325 148.349C303.489 133.888 310.719 122.01 320.015 112.714C329.569 103.418 341.06 96.5751 354.488 92.1853C367.915 87.5373 382.892 85.2133 399.419 85.2133C415.945 85.2133 430.793 87.5373 443.962 92.1853C457.389 96.5751 468.751 103.418 478.047 112.714C487.602 122.01 494.961 133.888 500.125 148.349C505.29 162.551 507.872 179.464 507.872 199.089C507.872 218.714 505.29 235.757 500.125 250.217C494.961 264.678 487.602 276.685 478.047 286.239C468.751 295.535 457.389 302.378 443.962 306.768C430.793 311.416 415.945 313.74 399.419 313.74ZM399.419 271.521C408.973 271.521 417.494 270.359 424.983 268.035C432.471 265.711 438.797 261.708 443.962 256.027C449.126 250.346 453 242.858 455.582 233.562C458.422 224.266 459.843 212.775 459.843 199.089C459.843 185.404 458.422 174.042 455.582 165.004C453 155.708 449.126 148.22 443.962 142.539C438.797 136.858 432.471 132.855 424.983 130.531C417.494 128.207 408.973 127.045 399.419 127.045C389.864 127.045 381.343 128.207 373.855 130.531C366.366 132.855 359.911 136.858 354.488 142.539C349.323 148.22 345.321 155.708 342.481 165.004C339.898 174.042 338.607 185.404 338.607 199.089C338.607 212.775 339.898 224.266 342.481 233.562C345.321 242.858 349.323 250.346 354.488 256.027C359.911 261.708 366.366 265.711 373.855 268.035C381.343 270.359 389.864 271.521 399.419 271.521ZM657.201 126.658C636.802 126.658 620.534 132.597 608.397 144.475C596.519 156.095 590.58 174.946 590.58 201.026C590.58 214.97 592.258 226.461 595.615 235.499C598.972 244.536 603.491 251.638 609.172 256.802C614.853 261.966 621.308 265.582 628.538 267.647C636.027 269.713 643.773 270.746 651.778 270.746C663.915 270.746 675.922 268.938 687.8 265.323C699.679 261.708 710.266 256.931 719.562 250.992L721.111 286.627C712.331 293.857 701.357 300.183 688.188 305.606C675.277 311.029 659.525 313.74 640.933 313.74C608.655 313.74 583.995 303.928 566.952 284.303C549.91 264.678 541.388 236.79 541.388 200.639C541.388 181.272 543.841 164.358 548.748 149.898C553.912 135.438 561.142 123.43 570.438 113.876C579.734 104.322 590.967 97.2206 604.136 92.5726C617.564 87.6664 632.541 85.2133 649.067 85.2133C676.697 85.2133 699.42 91.2815 717.238 103.418L716.076 142.151C707.038 136.987 697.355 133.114 687.026 130.531C676.955 127.949 667.013 126.658 657.201 126.658ZM900.471 101.869V140.215C888.851 135.308 877.36 131.822 865.998 129.757C854.894 127.691 845.211 126.658 836.948 126.658C823.004 126.658 813.191 129.111 807.511 134.017C802.088 138.665 799.377 144.346 799.377 151.06C799.377 157.774 802.088 163.326 807.511 167.715C813.191 172.105 823.391 175.72 838.11 178.561C864.19 183.467 882.782 191.601 893.886 202.963C904.99 214.066 910.541 228.527 910.541 246.344C910.541 258.739 908.088 269.326 903.182 278.105C898.534 286.627 892.337 293.47 884.59 298.634C876.843 304.057 867.805 307.93 857.477 310.254C847.406 312.578 836.948 313.74 826.103 313.74C810.609 313.74 796.794 311.803 784.658 307.93C772.521 304.315 762.193 299.538 753.671 293.599V254.478C764.258 259.642 775.362 263.903 786.982 267.26C798.602 270.617 811.126 272.295 824.553 272.295C838.497 272.295 848.439 270.23 854.378 266.098C860.575 261.708 863.674 255.511 863.674 247.506C863.674 240.792 860.963 235.111 855.54 230.463C850.117 225.815 839.659 222.071 824.166 219.231C809.447 216.907 797.44 213.55 788.144 209.16C778.848 204.512 771.489 199.089 766.066 192.892C760.643 186.695 756.899 180.11 754.833 173.138C753.026 165.908 752.122 158.678 752.122 151.447C752.122 140.086 754.059 130.273 757.932 122.01C762.063 113.489 767.744 106.517 774.975 101.094C782.463 95.6713 791.243 91.6689 801.313 89.0866C811.642 86.5044 823.133 85.2133 835.786 85.2133C847.664 85.2133 858.897 86.5044 869.484 89.0866C880.329 91.6689 890.658 95.9295 900.471 101.869Z" fill="black"></path></svg>
</a></div>
<div class="siteReadingControls"><div class="siteMenuCluster">
<button class="siteMenuToggle" type="button" aria-expanded="false" aria-controls="mobile-navigation-panel" aria-label="展开导航菜单" data-site-menu-toggle=""><svg class="siteMenuToggleIcon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><path d="M5 8h14M5 16h14"></path></svg></button>
<div class="siteMenuPanel" id="mobile-navigation-panel"><div class="siteMenuLinks"><div class="siteMenuGroup" style="--nav-reveal-delay:710ms">
<button class="siteMenuGroupToggle" type="button" aria-expanded="false" aria-label="展开产品子菜单" aria-controls="mobile-navigation-panel-products" data-site-group-toggle=""><span>产品</span><svg viewBox="0 0 16 16" aria-hidden="true"><path d="M4 6l4 4 4-4" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"></path></svg></button>
<div class="siteMenuContent megaMenu--products" id="mobile-navigation-panel-products" data-menu-key="products" hidden="" aria-label="产品菜单">
<div class="megaInner megaInner--triple"><div class="megaCol"><p class="megaLabel">AI付</p><div class="megaResources">
<a class="megaResource" href="/products/agent-pay" data-aspm-click="ca125656.da216207" data-aspm-desc="AI付官网页头导航-智能体支付">
<span class="megaResourceLogo" data-product-logo="agent"><img class="navProductSilhouette" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/next/assets/product-badges/agent-silhouette.svg" alt="" width="28" height="28"><img class="navProductDetail" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/next/assets/product-badges/agent.svg" alt="" width="28" height="28"></span>
<span class="megaResourceTitle">Agent Pay</span>
<span class="megaResourceChinese">智能体支付</span>
<span class="megaResourceDesc">连接智能体、用户与商品服务</span>
</a>
<div class="megaSubResources megaSubResources--scenes" role="group" aria-label="Agent Pay子产品">
<a class="megaResource megaResource--secondary" href="/products/pc-agent-pay" data-aspm-click="ca125656.da216213" data-aspm-desc="AI付官网页头导航-办公智能体">
<span class="megaResourceTitle">办公智能体支付</span><svg class="megaSceneArrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14m-6-6 6 6-6 6"></path></svg>
<span class="megaResourceDesc" aria-hidden="true"></span>
</a>
<a class="megaResource megaResource--secondary" href="/products/mobile-agent-pay" data-aspm-click="ca125656.da216215" data-aspm-desc="AI付官网页头导航-移动智能体">
<span class="megaResourceTitle">移动智能体支付</span><svg class="megaSceneArrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14m-6-6 6 6-6 6"></path></svg>
<span class="megaResourceDesc" aria-hidden="true"></span>
</a>
<a class="megaResource megaResource--secondary" href="/products/device-agent-pay">
<span class="megaResourceTitle">新终端智能体支付</span><svg class="megaSceneArrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14m-6-6 6 6-6 6"></path></svg>
<span class="megaResourceDesc" aria-hidden="true"></span>
</a>
</div></div></div><div class="megaCol"><p class="megaLabel">AI收</p><div class="megaResources">
<a class="megaResource" href="/products/vibe-pay" data-aspm-click="ca125656.da216212" data-aspm-desc="AI付官网页头导航-应用收款">
<span class="megaResourceLogo" data-product-logo="vibe"><img class="navProductSilhouette" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/next/assets/product-badges/vibe-silhouette.svg" alt="" width="28" height="28"><img class="navProductDetail" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/next/assets/product-badges/vibe.svg" alt="" width="28" height="28"></span>
<span class="megaResourceTitle">Vibe Pay</span>
<span class="megaResourceChinese">AI 应用收款</span>
<span class="megaResourceDesc">网页与移动应用统一收款</span>
</a>
<a class="megaResource" href="https://skillpay.alipay.com/?chinfo=aipay" target="_blank" rel="noopener noreferrer" data-aspm-click="ca125656.da216198" data-aspm-desc="AI付官网页头导航-技能付费">
<span class="megaResourceLogo" data-product-logo="skill"><img class="navProductSilhouette" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/next/assets/product-badges/skill-silhouette.svg" alt="" width="28" height="28"><img class="navProductDetail" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/next/assets/product-badges/skill-outline.svg" alt="" width="28" height="28"></span>
<span class="megaResourceTitle">Skill Pay<svg class="megaResourceExternalIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7 17 17 7M7 7h10v10"></path></svg></span>
<span class="megaResourceChinese">AI技能收款</span>
<span class="megaResourceDesc">面向 Agent 的 Skill 收款</span>
</a>
<a class="megaResource" href="/products/machine-pay" data-aspm-click="ca125656.da216202" data-aspm-desc="AI付官网页头导航-按量付费">
<span class="megaResourceLogo" data-product-logo="machine"><img class="navProductSilhouette" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/next/assets/product-badges/machine-silhouette.svg" alt="" width="28" height="28"><img class="navProductDetail" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/next/assets/product-badges/machine.svg" alt="" width="28" height="28"></span>
<span class="megaResourceTitle">Machine Pay</span>
<span class="megaResourceChinese">AI 按量付费</span>
<span class="megaResourceDesc">基于用量的灵活计费</span>
</a>
</div></div><div class="megaCol"><p class="megaLabel">Token Pay</p><div class="megaResources">
<a class="megaResource" href="/products/token-pay" data-aspm-click="ca125656.da216219" data-aspm-desc="AI付官网页头导航-连续订阅">
<span class="megaResourceLogo" data-product-logo="token"><img class="navProductSilhouette" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/next/assets/product-badges/token-silhouette.svg" alt="" width="28" height="28"><img class="navProductDetail" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/next/assets/product-badges/token.svg" alt="" width="28" height="28"></span>
<span class="megaResourceTitle">AI 连续订阅</span>
<span class="megaResourceDesc">订阅管理与周期计费</span>
</a>
</div></div></div>
</div></div><div class="siteMenuGroup" style="--nav-reveal-delay:640ms">
<button class="siteMenuGroupToggle active" type="button" aria-expanded="false" aria-label="展开开发者子菜单" aria-controls="mobile-navigation-panel-developers" data-site-group-toggle=""><span>开发者</span><svg viewBox="0 0 16 16" aria-hidden="true"><path d="M4 6l4 4 4-4" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"></path></svg></button>
<div class="siteMenuContent megaMenu--developers" id="mobile-navigation-panel-developers" data-menu-key="developers" hidden="" aria-label="开发者菜单">
<div class="megaInner megaInner--triple"><div class="megaCol"><p class="megaLabel">文档</p><div class="megaResources">
<a class="megaResource" href="/docs/overview.html" data-aspm-click="ca125656.da216216" data-aspm-desc="AI付官网页头导航-开发文档">
<span class="megaResourceTitle">Docs</span>
<span class="megaResourceDesc">开发者文档中心</span>
</a>
</div></div><div class="megaCol"><p class="megaLabel">工具箱</p><div class="megaResources">
<a class="megaResource" href="/developers/skill" data-aspm-click="ca125656.da216209" data-aspm-desc="AI付官网页头导航-技能工具箱">
<span class="megaResourceTitle">Skills</span>
<span class="megaResourceDesc">支付集成专业技能</span>
</a>
<a class="megaResource" href="https://open.alipay.com/develop/sandbox/app" target="_blank" rel="noopener noreferrer" data-aspm-click="ca125656.da216204" data-aspm-desc="AI付官网页头导航-沙箱">
<span class="megaResourceTitle">Sandbox</span>
<span class="megaResourceDesc">安全测试环境</span>
</a>
</div></div><div class="megaCol"><p class="megaLabel">资源</p><div class="megaResources">
<a class="megaResource" href="/developers/benchmark" data-aspm-click="ca125656.da216214" data-aspm-desc="AI付官网页头导航-评测">
<span class="megaResourceTitle">Benchmark</span>
<span class="megaResourceDesc">支付基准测试</span>
</a>
<a class="megaResource" href="/developers/blog" data-aspm-click="ca125656.da216197" data-aspm-desc="AI付官网页头导航-博客">
<span class="megaResourceTitle">Blog</span>
<span class="megaResourceDesc">官方博客</span>
</a>
<a class="megaResource" href="/developers/changelog" data-aspm-click="ca125656.da216218" data-aspm-desc="AI付官网页头导航-更新日志">
<span class="megaResourceTitle">Changelog</span>
<span class="megaResourceDesc">产品更新日志</span>
</a>
</div></div></div>
</div></div><a style="--nav-reveal-delay:570ms" href="/community" data-aspm-click="ca125656.da223512" data-aspm-desc="AI付官网页头导航-社区">社区</a><a style="--nav-reveal-delay:500ms" href="/community/events/payathon-2026" data-aspm-click="ca125656.da218852" data-aspm-desc="AI付官网页头导航-PAYATHON 2026">黑客松</a><a style="--nav-reveal-delay:430ms" href="/about" data-aspm-click="ca125656.da216211" data-aspm-desc="AI付官网页头导航-关于我们">关于我们</a><div class="siteMenuGroup" style="--nav-reveal-delay:360ms">
<button class="siteMenuGroupToggle" type="button" aria-expanded="false" aria-label="展开可信智能体商业子菜单" aria-controls="mobile-navigation-panel-act-protocol" data-site-group-toggle=""><span>可信智能体商业</span><svg viewBox="0 0 16 16" aria-hidden="true"><path d="M4 6l4 4 4-4" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"></path></svg></button>
<div class="siteMenuContent" id="mobile-navigation-panel-act-protocol" data-menu-key="act-protocol" hidden="" aria-label="可信智能体商业菜单">
<div class="megaInner megaInner--single"><div class="megaCol"><div class="megaResources">
<a class="megaResource" href="https://www.act-protocol.com/" target="_blank" rel="noopener noreferrer" data-aspm-click="ca125656.da216201" data-aspm-desc="AI付官网页头导航-可信商业协议">
<span class="megaResourceTitle">ACT 协议</span>
<span class="megaResourceDesc">面向智能体商业的开放协议框架</span>
</a>
<a class="megaResource" href="/act/apass" data-aspm-click="ca125656.da216217" data-aspm-desc="AI付官网页头导航-可信身份">
<span class="megaResourceTitle">APASS</span>
<span class="megaResourceDesc">智能体可信身份基础设施</span>
</a>
</div></div></div>
</div></div></div></div>
</div></div>
<div class="navActions" data-nav-auth="">
<a class="navButton navButtonSoft" href="/open-flow/console" data-nav-console="" data-aspm-click="ca125656.da216199" data-aspm-desc="AI付官网页头导航-控制台" data-onboarding-entry="" data-onboarding-mode="console" hidden="">控制台</a>
<a class="navButton navButtonDark" href="/docs/vibe-pay/nowpay/nowpay-intro.html?aipay_login=1&amp;aipay_return_to=%2Fdocs%2Fvibe-pay%2Fnowpay%2Fnowpay-intro.html" data-nav-login="" data-aspm-click="ca125656.da216205" data-aspm-desc="AI付官网页头导航-登录" data-onboarding-entry="" data-onboarding-mode="stay" data-account-login-entry=""><span data-onboarding-entry-label="">登录</span></a>
<div class="navUser" data-nav-user="" hidden=""><button class="navUserTrigger" type="button" aria-haspopup="menu" aria-expanded="false" data-nav-user-trigger=""><span class="navUserAvatar" aria-hidden="true"><img class="navUserAvatarImage" alt="" data-nav-user-avatar-image="" hidden=""></span><span class="navUserName" data-nav-user-name="">开发者</span><svg class="navUserArrow" viewBox="0 0 15 14" aria-hidden="true"><path d="M4.25 5.25L7.5 8.5L10.75 5.25" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"></path></svg></button>
<div class="navUserMenu" role="menu" aria-hidden="true" data-nav-user-menu=""><a class="navUserMenuItem" role="menuitem" href="/open-flow/console" data-nav-console-menu="" data-aspm-click="ca125656.da216199" data-aspm-desc="AI付官网页头导航-控制台" data-onboarding-entry="" data-onboarding-mode="console">控制台</a><button class="navUserMenuItem" type="button" role="menuitem" data-nav-switch-account="" hidden="">切换账号</button><button class="navUserMenuItem" type="button" role="menuitem" data-nav-logout="">退出登录</button></div>
</div>
</div>
</nav>
</header><script>  if (!window.__releaseSiteMenuBound) {
window.__releaseSiteMenuBound = true;
const desktop = matchMedia('(min-width: 981px)');
const reducedMotion = matchMedia('(prefers-reduced-motion: reduce)');
const menuTextMeasure = document.createElement('canvas').getContext('2d');
const pressAnimations = new Map();
const clearPressAnimations = () => {
pressAnimations.forEach((animation) => animation.cancel());
pressAnimations.clear();
};
const pressIsland = (cluster) => {
const surface = cluster.querySelector(desktop.matches ? '.siteMenuPanel' : '.siteMenuToggle');
const previous = pressAnimations.get(surface);
const start = getComputedStyle(surface).translate;
previous?.cancel();
pressAnimations.delete(surface);
if (reducedMotion.matches || document.hidden) return;
const animation = surface.animate([
{ translate: start === 'none' ? '0 0' : start, offset: 0 },
{ translate: '0 6px', offset: .3, easing: 'cubic-bezier(.22,1,.36,1)' },
{ translate: '0 0', offset: 1 },
], { duration: 340, easing: 'ease-out' });
pressAnimations.set(surface, animation);
animation.onfinish = () => {
if (pressAnimations.get(surface) === animation) pressAnimations.delete(surface);
};
};
reducedMotion.addEventListener('change', clearPressAnimations);
document.addEventListener('visibilitychange', () => {
if (document.hidden) clearPressAnimations();
});
const islandSizes = new WeakMap();
const sizeIsland = (nav, closing = false) => {
if (!desktop.matches) return;
const cluster = nav.querySelector('.siteMenuCluster');
const links = nav.querySelector('.siteMenuLinks');
const panel = cluster.querySelector('.siteMenuPanel');
// Flow panels start hidden. A zero-width measurement would collapse the
// capsule underneath the account area until fonts or resize run again.
if (!links.getClientRects().length) return;
const content = nav.querySelector('.siteMenuContent:not([hidden])');
const cached = islandSizes.get(nav);
// Closing changes state only: keep the exiting menu's measured bounds.
if (closing && !content && cached) {
cluster.style.setProperty('--island-width', `${cached}px`);
cluster.removeAttribute('data-island-expanded');
return;
}
// Measuring the resting navigation is layout setup, not an interaction.
// Do not animate its fallback width alongside the independent badge.
const restingMeasure = !content && !cluster.hasAttribute('data-island-expanded');
// The reading-nav layout event also measures during its 360ms close.
// Suppressing the panel transition here would hide it immediately.
const suppressRestTransition = restingMeasure && !(nav.hasAttribute('data-reading-nav') && nav.hasAttribute('data-reading-interacted') && matchMedia('(min-width: 1601px)').matches);
if (suppressRestTransition) panel.style.transition = 'none';
const restWidth = Math.ceil(links.getBoundingClientRect().width);
islandSizes.set(nav, restWidth);
cluster.style.setProperty('--island-rest-width', `${restWidth}px`);
// Tabs stay right-aligned; reserve a separate upper-left berth for the IP.
// Full navigation and the IP share the >980px breakpoint.
const faceWidth = restWidth + (nav.hasAttribute('data-menu-no-ip') ? 0 : 72);
// The lower menu's generous reading width must not stretch the top shell.
const openWidth = faceWidth;
cluster.style.setProperty('--island-open-width', `${openWidth}px`);
cluster.style.setProperty('--island-width', `${content ? openWidth : restWidth}px`);
// Keep the original upper shell and eye anchor, but give the content its
// own width/position. Column text is measured rather than keyed by tab order.
const reading = nav.hasAttribute('data-reading-nav');
// Opening a submenu adds only the eye berth, never vertical padding.
const upperHeight = reading ? Math.ceil(links.getBoundingClientRect().height) : 40;
cluster.style.setProperty('--island-height', `${upperHeight}px`);
cluster.style.setProperty('--dropdown-top', `${upperHeight}px`);
if (content) {
cluster.dataset.menuSurface = content.dataset.menuKey === 'payathon' ? 'activity' : 'standard';
const columns = Array.from(content.querySelectorAll('.megaCol'));
const columnWidths = columns.map((column) => {
let width = 200;
column.querySelectorAll('.megaResourceTitle,.megaResourceDesc,.megaResourceChinese,.megaLabel').forEach((label) => {
const style = getComputedStyle(label);
menuTextMeasure.font = `${style.fontWeight} ${style.fontSize} ${style.fontFamily}`;
const textWidth = menuTextMeasure.measureText(label.textContent.trim()).width;
const logoWidth = label.closest('.megaResource')?.querySelector('.megaResourceLogo') ? 38 : 0;
width = Math.max(width, Math.min(320, textWidth + 40 + logoWidth));
});
return Math.ceil(width);
});
const compact = content.dataset.menuKey === 'act-protocol';
const activity = content.dataset.menuKey === 'payathon';
const width = Math.min(document.documentElement.clientWidth - 48, activity ? 340 : compact
? columnWidths.reduce((sum, value) => sum + value, 0) + Math.max(0, columns.length - 1) * 12 + 24
: 900);
content.style.setProperty('--dropdown-columns', `repeat(${columns.length},minmax(0,1fr))`);
cluster.style.setProperty('--dropdown-width', `${width}px`);
const toggle = content.parentElement.querySelector('[data-site-group-toggle]');
const toggleRect = toggle.getBoundingClientRect();
const panelRight = cluster.getBoundingClientRect().right;
// Use the destination width, not an in-progress transition measurement.
const preferredLeft = activity ? panelRight - width : compact ? toggleRect.left + toggleRect.width / 2 - width / 2
: panelRight - openWidth;
const left = Math.max(24, Math.min(document.documentElement.clientWidth - width - 24,
preferredLeft));
cluster.style.setProperty('--dropdown-right', `${panelRight - left - width}px`);
cluster.style.setProperty('--dropdown-height', `${Math.ceil(content.getBoundingClientRect().height)}px`);
}
cluster.toggleAttribute('data-island-expanded', Boolean(content));
if (suppressRestTransition) {
void panel.offsetWidth;
panel.style.removeProperty('transition');
}
};
const closeGroups = (nav, restoreFocus = false) => {
const active = nav.querySelector('[data-site-group-toggle][aria-expanded="true"]');
nav.querySelectorAll('.siteMenuGroup').forEach((group) => {
group.querySelector('[data-site-group-toggle]').setAttribute('aria-expanded', 'false');
group.querySelector('.siteMenuContent').hidden = true;
});
if (restoreFocus && active) active.focus();
sizeIsland(nav, true);
};
const syncPanel = (nav) => {
const open = nav.classList.contains('is-menu-open');
const panel = nav.querySelector('.siteMenuPanel');
const hidden = desktop.matches
? matchMedia('(min-width: 1601px)').matches && nav.hasAttribute('data-reading-nav') && !nav.hasAttribute('data-reading-nav-open') && !nav.hasAttribute('data-reading-fit')
: !open;
panel.inert = hidden;
panel.setAttribute('aria-hidden', String(hidden));
const toggle = nav.querySelector('[data-site-menu-toggle]');
toggle.setAttribute('aria-expanded', String(open));
toggle.setAttribute('aria-label', open ? '收起导航菜单' : '展开导航菜单');
toggle.querySelector('.siteMenuToggleIcon path').setAttribute('d', open ? 'M6 6l12 12M6 18L18 6' : 'M5 8h14M5 16h14');
};
const closeMenu = (nav, restoreFocus = false) => {
const wasOpen = nav.classList.contains('is-menu-open');
closeGroups(nav, restoreFocus && desktop.matches);
nav.classList.remove('is-menu-open');
syncPanel(nav);
if (restoreFocus && wasOpen && !desktop.matches) nav.querySelector('[data-site-menu-toggle]').focus();
};
const openMenu = (nav) => {
nav.classList.add('is-menu-open');
syncPanel(nav);
};
const syncNavigation = () => document.querySelectorAll('.siteMenuNav').forEach((nav) => closeMenu(nav));
desktop.addEventListener('change', syncNavigation);
const initializedNavigations = new WeakSet();
const flowNavigationObserver = new ResizeObserver(entries => {
entries.forEach(({ target }) => sizeIsland(target.closest('.siteMenuNav')));
});
window.addEventListener('pagehide', event => {
if (!event.persisted) flowNavigationObserver.disconnect();
});
const initializeNavigation = () => {
document.querySelectorAll('.siteMenuNav').forEach(nav => {
// Initial inline execution and astro:page-load may share the same DOM.
if (initializedNavigations.has(nav)) return;
initializedNavigations.add(nav);
// ResizeObserver runs after a hidden flow panel becomes measurable,
// before paint, without waiting for account/font/network completion.
if (nav.closest('[data-onboarding-panel]')) {
flowNavigationObserver.observe(nav.querySelector('.siteMenuLinks'));
}
closeMenu(nav);
});
};
document.addEventListener('astro:page-load', initializeNavigation);
initializeNavigation();
window.addEventListener('resize', () => document.querySelectorAll('.siteMenuNav').forEach(nav => sizeIsland(nav)));
document.addEventListener('aipay:navigation-layout', (event) => {
if (event.target instanceof Element && event.target.matches('.siteMenuNav')) sizeIsland(event.target);
});
document.fonts.ready.then(() => document.querySelectorAll('.siteMenuNav').forEach(nav => sizeIsland(nav)));
document.addEventListener('click', (event) => {
const target = event.target;
if (!(target instanceof Element)) return;
const cluster = target.closest('.siteMenuCluster');
if (cluster && target.closest('a, button')) pressIsland(cluster);
const toggle = target.closest('[data-site-menu-toggle]');
if (toggle) {
const nav = toggle.closest('.siteMenuNav');
if (nav.classList.contains('is-menu-open')) { closeMenu(nav); return; }
document.querySelectorAll('.siteMenuNav').forEach((other) => closeMenu(other));
openMenu(nav);
return;
}
const groupToggle = target.closest('[data-site-group-toggle]');
if (groupToggle) {
const group = groupToggle.closest('.siteMenuGroup');
const willOpen = groupToggle.getAttribute('aria-expanded') !== 'true';
const panel = group.closest('.siteMenuPanel');
const island = group.closest('.siteMenuCluster');
// End the previous menu before changing shared geometry. Otherwise its
// discrete display exit inherits the next menu's width and reflows.
const switching = willOpen && Boolean(panel.querySelector('.siteMenuContent:not([hidden])'));
if (switching) island.setAttribute('data-menu-reset', '');
panel.querySelectorAll('.siteMenuGroup').forEach((other) => {
other.querySelector('[data-site-group-toggle]').setAttribute('aria-expanded', 'false');
other.querySelector('.siteMenuContent').hidden = true;
});
if (switching) {
void panel.offsetHeight;
island.removeAttribute('data-menu-reset');
}
groupToggle.setAttribute('aria-expanded', String(willOpen));
group.querySelector('.siteMenuContent').hidden = !willOpen;
sizeIsland(group.closest('.siteMenuNav'), !willOpen);
return;
}
document.querySelectorAll('.siteMenuNav').forEach((nav) => {
if (!nav.contains(target) || target.closest('a') || (nav.querySelector('[data-menu-key="payathon"]:not([hidden])') && !target.closest('.activityEntry'))) closeMenu(nav);
});
});
document.addEventListener('keydown', (event) => {
if (event.key !== 'Escape') return;
document.querySelectorAll('.siteMenuNav').forEach((nav) => closeMenu(nav, true));
});
document.addEventListener('focusin', (event) => {
document.querySelectorAll('.siteMenuNav').forEach((nav) => {
if (!nav.contains(event.target)) closeMenu(nav);
});
});
document.addEventListener('astro:before-swap', () => {
clearPressAnimations();
document.querySelectorAll('.siteMenuNav').forEach((nav) => closeMenu(nav));
});
}
</script>
<div class="docsPage" data-docs-page="" data-docs-pathname="/docs/vibe-pay/nowpay/nowpay-intro.html">
<div class="doc-app siteFrame doc-app--article doc-app--has-toc">
<aside id="docSidebar" class="doc-sidebar" aria-label="开发者文档"></aside>
<div class="docBody">
<main class="docMain">
<article class="docArticle docsArticle">
<header class="docsHero">
<nav class="docsBreadcrumb" aria-label="文档路径"><a href="/docs/overview.html">文档</a><span class="docsBreadcrumbSeparator" aria-hidden="true">/</span><a href="/docs/vibe-pay.html">Vibe Pay · AI应用收款</a><span class="docsBreadcrumbSeparator" aria-hidden="true">/</span><a href="/docs/groups/5e61b2b711f697d0.html">智能收款套件-即刻收</a></nav>
<h1 class="docsTitle">产品介绍</h1>
<div class="docsActions" aria-label="文档操作" data-aspm="c506398" data-aspm-desc="文档操作" data-aspm-expo="">
<button type="button" data-docs-copy-markdown="" aria-live="polite" data-aspm-click="c506398.d773284" data-aspm-desc="文档操作-复制文档内容" data-aspm-expo=""><svg class="docsCopyIcon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><g class="docsCopyGlyph"><rect x="8" y="8" width="12" height="12" rx="2"></rect><path d="M16 8V5a2 2 0 0 0-2-2H5a2 2 0 0 0-2 2v9a2 2 0 0 0 2 2h3"></path></g><path class="docsCheckGlyph" d="m5 12 4.5 4.5L19 7" stroke-linecap="round" stroke-linejoin="round"></path></svg><span>复制给 Agent 阅读</span></button>
<details class="docsMoreActions"><summary aria-label="更多文档操作"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m6 9 6 6 6-6"></path></svg></summary><div class="docsMorePanel"><a href="/docs/vibe-pay/nowpay/nowpay-intro.md">以 Markdown 格式查看</a><a href="/docs/vibe-pay/nowpay/llms.txt">查看 llms.txt 索引</a></div></details>
</div>
<p class="docsUpdated">最后更新于 <time datetime="2026-11-21T09:04:15.000Z">2026-11-21 17:04:15</time></p>
</header>
<div id="docs-react-root" class="docsReactRoot" data-docs-render-root="" hidden=""></div>
<div id="docs-static-content" class="docsBody docsStaticFallback" data-docs-static-content=""><h1 id="智能收款套件产品介绍">智能收款套件产品介绍</h1>
<h2 id="产品特色">产品特色</h2>
<p>智能收款套件是 Vibe Pay 面向 AI 创作者提供的一种快速商业化模式。套件将下单支付、订单管理、权益管理等支付及关联能力组合提供，创作者只需设计应用在什么情况下引导用户付费，并在支付成功后开放相应功能，无需重复建设完整的交易配套。</p>
<ul>
<li><strong>开箱即用的商业闭环：</strong> 下单支付、支付结果处理、订单管理与权益管理等能力内置提供，减少从创意到上线过程中需要自行开发的商业化基础功能。</li>
<li><strong>聚焦应用体验：</strong> 创作者主要负责设计付费触发时机及支付成功后的应用功能放行，可以将更多精力投入产品创意和使用体验。</li>
<li><strong>保留关键定制空间：</strong> 创作者可自主决定在应用内何时引导支付、售卖什么内容或权益，以及支付成功后开放哪些功能。</li>
<li><strong>对 AI 创作者更友好：</strong> 适合希望快速验证创意、降低开发投入，或不熟悉支付系统建设的 AI 创作者。</li>
<li><strong>支持网页与移动应用：</strong> 可承接网页应用和移动应用的商业化需求。</li>
<li><strong>依托成熟支付能力：</strong> 为应用提供成熟、可靠的收款能力，并通过套件降低支付及其配套能力的接入复杂度。</li>
</ul>
<h2 id="产品交互">产品交互</h2>
<h3 id="收款方配置商品">收款方配置商品</h3>
<img class="docsSchemaImage" src="https://mdn.alipayobjects.com/aipay_assets/afts/file/9MIHSan80poAAAAAYnAAAAgAeoh5AQJr" alt="" style="width:100%">
<p>支持多种收费模式： 一次性买断、次数、额度、时长</p>
<img class="docsSchemaImage" src="https://mass.alipay.com/aipay_assets/afts/file/P-itT4GUBB8AAAAAgDAAAAgAeoh5AQJr" alt="" style="width:100%">
<h3 id="消费方购买商品">消费方购买商品</h3>
<img class="docsSchemaImage" src="https://mdn.alipayobjects.com/aipay_assets/afts/file/UoAgT4mGeVsAAAAAgBAAAAgAeoh5AQJr" alt="" style="width:100%">
<p>无需研发，用户跳转支付宝支付时，自动根据商品的收费模式渲染适配的支付页面</p>
<img class="docsSchemaImage" src="https://mass.alipay.com/aipay_assets/afts/file/a123S4rfRSIAAAAAgDAAAAgAeoh5AQJr" alt="" style="width:100%">
<h2 id="典型场景">典型场景</h2>
<p>智能收款套件适用于希望快速为 AI 应用增加付费能力，同时不希望自行开发订单和权益管理等商业化基础设施的创作者。</p>
<h3 id="快速验证-ai-应用商业模式">快速验证 AI 应用商业模式</h3>
<p>适合通过 AI 创作平台或自然语言编程平台完成应用开发，希望快速加入付费环节、验证市场需求的创作者。创作者可直接使用合作平台提供的智能收款套件，将开发重心放在应用功能和用户体验上。</p>
<h3 id="网页与移动应用商业化">网页与移动应用商业化</h3>
<p>支持创作者为网页应用或移动应用接入收款能力。创作者负责定义应用内的付费触发点，智能收款套件承接下单支付、支付结果处理及相关交易管理。</p>
<h3 id="多种收费模式">多种收费模式</h3>
<p>智能收款套件可用于多种应用商业场景，包括：</p>
<ul>
<li><strong>一次性买断：</strong> 用户一次付费后，获得工具、内容或功能的长期使用权。</li>
<li><strong>次数包：</strong> 用户购买固定次数，用于生成、导出、分析等按次消耗的应用功能。</li>
<li><strong>积分包：</strong> 用户购买积分，并使用积分兑换或消耗不同的应用功能。</li>
<li><strong>时长包：</strong> 用户购买一定时间范围内的应用使用权，例如购买 1 个月使用权。</li>
</ul>
<h2 id="商业化基础设施">商业化基础设施</h2>
<p>智能收款套件将应用商业化所需的核心能力组合提供：</p>
<ul>
<li><strong>下单支付：</strong> 承接应用内的下单、支付及支付结果处理。</li>
<li><strong>订单管理：</strong> 内置订单查询、订单状态及订单信息管理能力。</li>
<li><strong>权益管理：</strong> 根据支付结果及配置规则发放、暂停或回收应用权益，并支持支付成功后开放相应功能。</li>
</ul>
<h2 id="准入条件">准入条件</h2>
<p>1、支持的账号类型：
<a href="https://opendocs.alipay.com/common/02kg61">支付宝个人账号</a>
、
<a href="https://opendocs.alipay.com/common/02kkum">支付宝企业账号</a></p>
<p>2、接入方式：智能收款套件支持创作者通过合作平台接入 或者 独立接入</p>
<p><strong>通过合作平台接入</strong></p>
<p>已合作平台包括</p>
<ul>
<li>灵光</li>
<li>观猹（<a href="https://pay.watcha.cn/">前往了解</a>）</li>
<li>WeaveFox（<a href="https://www.weavefox.cn/extensions/services/vibe-pay">前往了解</a>）</li>
<li>QMuse（<a href="https://www.qmuse.cn/home/skill/yoz8oenxlkes">前往了解</a>）</li>
</ul>
<p>创作者可前往上述合作平台了解具体接入方式。</p>
<p>有意向提供智能收款套件的平台，可提交合作申请，<a href="https://render.alipay.com/p/yuyan/180022670000179729/index.html?type=platform">申请成为合作平台</a>。</p>
<p><strong>创作者独立接入</strong></p>
<p>创作者独立接入已定向开放，申请获批加入白名单后方可接入。</p>
<p>可前往
<a href="https://aipay.alipay.com/docs/vibe-pay/nowpay/direct/nowpay-direct.html">接入指南</a></p>
<h2 id="结算">结算</h2>
<p><strong>收款账户</strong>：默认收款到签约账号的支付宝余额账户，实时到账</p>
<p></p><div><strong>注意</strong>：</div>根据相关规定，如果是首次签约收单产品且未满 90 日或连续交易未满 30 日的商家，收款的资金都将于次日结算到收款账户<p></p>
<h2 id="费率">费率</h2>
<p>智能收款套件的费率由收单产品（
<a href="https://opendocs.alipay.com/mini/053llc?pathHash=d81d3a2a">JSAPI支付</a>
）和 即刻收商品经营 组成。</p>
<table>
<thead>
<tr>
<th>产品</th>
<th>费率</th>
</tr>
</thead>
<tbody>
<tr>
<td>JSAPI支付</td>
<td>0.6%~1%。<a href="https://opendocs.alipay.com/mini/053llc?pathHash=d81d3a2a#5%20%E8%AE%A1%E8%B4%B9%E6%A8%A1%E5%BC%8F">费率说明</a></td>
</tr>
<tr>
<td>即刻收商品经营</td>
<td>0.4%</td>
</tr>
</tbody>
</table>
<h2 id="开通和接入流程">开通和接入流程</h2>
<h3 id="创作者接入">创作者接入</h3>
<ol>
<li>选择已接入智能收款套件的合作平台。</li>
<li>在合作平台创建或入驻应用。</li>
<li>按合作平台提供的流程配置应用的付费触发条件、售卖内容或权益。</li>
<li>使用平台提供的下单支付、订单管理和权益管理能力完成应用商业化。</li>
</ol>
<p>创作者独立接入已定向开放，申请获批加入白名单后方可接入，详见<a href="https://aipay.alipay.com/docs/vibe-pay/nowpay/direct/nowpay-direct.html">接入指南</a>。</p>
<h3 id="平台接入">平台接入</h3></div>
<script type="application/json" id="docs-markdown-data" data-docs-markdown-data="">{"title":"产品介绍","content":"# 智能收款套件产品介绍\n\n## 产品特色\n\n智能收款套件是 Vibe Pay 面向 AI 创作者提供的一种快速商业化模式。套件将下单支付、订单管理、权益管理等支付及关联能力组合提供，创作者只需设计应用在什么情况下引导用户付费，并在支付成功后开放相应功能，无需重复建设完整的交易配套。\n\n- **开箱即用的商业闭环：** 下单支付、支付结果处理、订单管理与权益管理等能力内置提供，减少从创意到上线过程中需要自行开发的商业化基础功能。\n- **聚焦应用体验：** 创作者主要负责设计付费触发时机及支付成功后的应用功能放行，可以将更多精力投入产品创意和使用体验。\n- **保留关键定制空间：** 创作者可自主决定在应用内何时引导支付、售卖什么内容或权益，以及支付成功后开放哪些功能。\n- **对 AI 创作者更友好：** 适合希望快速验证创意、降低开发投入，或不熟悉支付系统建设的 AI 创作者。\n- **支持网页与移动应用：** 可承接网页应用和移动应用的商业化需求。\n- **依托成熟支付能力：** 为应用提供成熟、可靠的收款能力，并通过套件降低支付及其配套能力的接入复杂度。\n\n## 产品交互\n### 收款方配置商品\n\n::aipay-image{src=\"https://mdn.alipayobjects.com/aipay_assets/afts/file/9MIHSan80poAAAAAYnAAAAgAeoh5AQJr\" width=\"100%\"}\n\n支持多种收费模式： 一次性买断、次数、额度、时长\n::aipay-image{src=\"https://mass.alipay.com/aipay_assets/afts/file/P-itT4GUBB8AAAAAgDAAAAgAeoh5AQJr\" width=\"100%\"}\n\n### 消费方购买商品\n\n::aipay-image{src=\"https://mdn.alipayobjects.com/aipay_assets/afts/file/UoAgT4mGeVsAAAAAgBAAAAgAeoh5AQJr\" width=\"100%\"}\n\n无需研发，用户跳转支付宝支付时，自动根据商品的收费模式渲染适配的支付页面\n::aipay-image{src=\"https://mass.alipay.com/aipay_assets/afts/file/a123S4rfRSIAAAAAgDAAAAgAeoh5AQJr\" width=\"100%\"}\n\n## 典型场景\n\n智能收款套件适用于希望快速为 AI 应用增加付费能力，同时不希望自行开发订单和权益管理等商业化基础设施的创作者。\n\n### 快速验证 AI 应用商业模式\n\n适合通过 AI 创作平台或自然语言编程平台完成应用开发，希望快速加入付费环节、验证市场需求的创作者。创作者可直接使用合作平台提供的智能收款套件，将开发重心放在应用功能和用户体验上。\n\n### 网页与移动应用商业化\n\n支持创作者为网页应用或移动应用接入收款能力。创作者负责定义应用内的付费触发点，智能收款套件承接下单支付、支付结果处理及相关交易管理。\n\n### 多种收费模式\n\n智能收款套件可用于多种应用商业场景，包括：\n\n- **一次性买断：** 用户一次付费后，获得工具、内容或功能的长期使用权。\n- **次数包：** 用户购买固定次数，用于生成、导出、分析等按次消耗的应用功能。\n- **积分包：** 用户购买积分，并使用积分兑换或消耗不同的应用功能。\n- **时长包：** 用户购买一定时间范围内的应用使用权，例如购买 1 个月使用权。\n\n\n## 商业化基础设施\n\n智能收款套件将应用商业化所需的核心能力组合提供：\n\n- **下单支付：** 承接应用内的下单、支付及支付结果处理。\n- **订单管理：** 内置订单查询、订单状态及订单信息管理能力。\n- **权益管理：** 根据支付结果及配置规则发放、暂停或回收应用权益，并支持支付成功后开放相应功能。\n\n\n## 准入条件\n1、支持的账号类型：\n[支付宝个人账号](https://opendocs.alipay.com/common/02kg61)\n、\n[支付宝企业账号](https://opendocs.alipay.com/common/02kkum)\n\n2、接入方式：智能收款套件支持创作者通过合作平台接入 或者 独立接入\n\n **通过合作平台接入**\n\n已合作平台包括\n\n- 灵光\n- 观猹（[前往了解](https://pay.watcha.cn/)）\n- WeaveFox（[前往了解](https://www.weavefox.cn/extensions/services/vibe-pay)）\n- QMuse（[前往了解](https://www.qmuse.cn/home/skill/yoz8oenxlkes)）\n\n创作者可前往上述合作平台了解具体接入方式。\n\n有意向提供智能收款套件的平台，可提交合作申请，[申请成为合作平台](https://render.alipay.com/p/yuyan/180022670000179729/index.html?type=platform)。\n\n\n\n**创作者独立接入**\n\n创作者独立接入已定向开放，申请获批加入白名单后方可接入。\n\n可前往\n[接入指南](https://aipay.alipay.com/docs/vibe-pay/nowpay/direct/nowpay-direct.html)\n\n\n\n## 结算\n**收款账户**：默认收款到签约账号的支付宝余额账户，实时到账\n\n:aipay-text[**注意**：]{color=\"#ff4d4f\"}根据相关规定，如果是首次签约收单产品且未满 90 日或连续交易未满 30 日的商家，收款的资金都将于次日结算到收款账户\n\n\n## 费率\n智能收款套件的费率由收单产品（\n[JSAPI支付](https://opendocs.alipay.com/mini/053llc?pathHash=d81d3a2a)\n）和 即刻收商品经营 组成。\n\n| 产品 | 费率 |\n| --- | --- |\n| JSAPI支付 | 0.6%~1%。[费率说明](https://opendocs.alipay.com/mini/053llc?pathHash=d81d3a2a#5%20%E8%AE%A1%E8%B4%B9%E6%A8%A1%E5%BC%8F)|\n| 即刻收商品经营 | 0.4% |\n\n\n## 开通和接入流程\n\n### 创作者接入\n\n1. 选择已接入智能收款套件的合作平台。\n2. 在合作平台创建或入驻应用。\n3. 按合作平台提供的流程配置应用的付费触发条件、售卖内容或权益。\n4. 使用平台提供的下单支付、订单管理和权益管理能力完成应用商业化。\n\n创作者独立接入已定向开放，申请获批加入白名单后方可接入，详见[接入指南](https://aipay.alipay.com/docs/vibe-pay/nowpay/direct/nowpay-direct.html)。\n\n### 平台接入\n\n","markdown":"# 智能收款套件产品介绍\n\n## 产品特色\n\n智能收款套件是 Vibe Pay 面向 AI 创作者提供的一种快速商业化模式。套件将下单支付、订单管理、权益管理等支付及关联能力组合提供，创作者只需设计应用在什么情况下引导用户付费，并在支付成功后开放相应功能，无需重复建设完整的交易配套。\n\n- **开箱即用的商业闭环：** 下单支付、支付结果处理、订单管理与权益管理等能力内置提供，减少从创意到上线过程中需要自行开发的商业化基础功能。\n- **聚焦应用体验：** 创作者主要负责设计付费触发时机及支付成功后的应用功能放行，可以将更多精力投入产品创意和使用体验。\n- **保留关键定制空间：** 创作者可自主决定在应用内何时引导支付、售卖什么内容或权益，以及支付成功后开放哪些功能。\n- **对 AI 创作者更友好：** 适合希望快速验证创意、降低开发投入，或不熟悉支付系统建设的 AI 创作者。\n- **支持网页与移动应用：** 可承接网页应用和移动应用的商业化需求。\n- **依托成熟支付能力：** 为应用提供成熟、可靠的收款能力，并通过套件降低支付及其配套能力的接入复杂度。\n\n## 产品交互\n### 收款方配置商品\n\n::aipay-image{src=\"https://mdn.alipayobjects.com/aipay_assets/afts/file/9MIHSan80poAAAAAYnAAAAgAeoh5AQJr\" width=\"100%\"}\n\n支持多种收费模式： 一次性买断、次数、额度、时长\n::aipay-image{src=\"https://mass.alipay.com/aipay_assets/afts/file/P-itT4GUBB8AAAAAgDAAAAgAeoh5AQJr\" width=\"100%\"}\n\n### 消费方购买商品\n\n::aipay-image{src=\"https://mdn.alipayobjects.com/aipay_assets/afts/file/UoAgT4mGeVsAAAAAgBAAAAgAeoh5AQJr\" width=\"100%\"}\n\n无需研发，用户跳转支付宝支付时，自动根据商品的收费模式渲染适配的支付页面\n::aipay-image{src=\"https://mass.alipay.com/aipay_assets/afts/file/a123S4rfRSIAAAAAgDAAAAgAeoh5AQJr\" width=\"100%\"}\n\n## 典型场景\n\n智能收款套件适用于希望快速为 AI 应用增加付费能力，同时不希望自行开发订单和权益管理等商业化基础设施的创作者。\n\n### 快速验证 AI 应用商业模式\n\n适合通过 AI 创作平台或自然语言编程平台完成应用开发，希望快速加入付费环节、验证市场需求的创作者。创作者可直接使用合作平台提供的智能收款套件，将开发重心放在应用功能和用户体验上。\n\n### 网页与移动应用商业化\n\n支持创作者为网页应用或移动应用接入收款能力。创作者负责定义应用内的付费触发点，智能收款套件承接下单支付、支付结果处理及相关交易管理。\n\n### 多种收费模式\n\n智能收款套件可用于多种应用商业场景，包括：\n\n- **一次性买断：** 用户一次付费后，获得工具、内容或功能的长期使用权。\n- **次数包：** 用户购买固定次数，用于生成、导出、分析等按次消耗的应用功能。\n- **积分包：** 用户购买积分，并使用积分兑换或消耗不同的应用功能。\n- **时长包：** 用户购买一定时间范围内的应用使用权，例如购买 1 个月使用权。\n\n\n## 商业化基础设施\n\n智能收款套件将应用商业化所需的核心能力组合提供：\n\n- **下单支付：** 承接应用内的下单、支付及支付结果处理。\n- **订单管理：** 内置订单查询、订单状态及订单信息管理能力。\n- **权益管理：** 根据支付结果及配置规则发放、暂停或回收应用权益，并支持支付成功后开放相应功能。\n\n\n## 准入条件\n1、支持的账号类型：\n[支付宝个人账号](https://opendocs.alipay.com/common/02kg61)\n、\n[支付宝企业账号](https://opendocs.alipay.com/common/02kkum)\n\n2、接入方式：智能收款套件支持创作者通过合作平台接入 或者 独立接入\n\n **通过合作平台接入**\n\n已合作平台包括\n\n- 灵光\n- 观猹（[前往了解](https://pay.watcha.cn/)）\n- WeaveFox（[前往了解](https://www.weavefox.cn/extensions/services/vibe-pay)）\n- QMuse（[前往了解](https://www.qmuse.cn/home/skill/yoz8oenxlkes)）\n\n创作者可前往上述合作平台了解具体接入方式。\n\n有意向提供智能收款套件的平台，可提交合作申请，[申请成为合作平台](https://render.alipay.com/p/yuyan/180022670000179729/index.html?type=platform)。\n\n\n\n**创作者独立接入**\n\n创作者独立接入已定向开放，申请获批加入白名单后方可接入。\n\n可前往\n[接入指南](https://aipay.alipay.com/docs/vibe-pay/nowpay/direct/nowpay-direct.html)\n\n\n\n## 结算\n**收款账户**：默认收款到签约账号的支付宝余额账户，实时到账\n\n:aipay-text[**注意**：]{color=\"#ff4d4f\"}根据相关规定，如果是首次签约收单产品且未满 90 日或连续交易未满 30 日的商家，收款的资金都将于次日结算到收款账户\n\n\n## 费率\n智能收款套件的费率由收单产品（\n[JSAPI支付](https://opendocs.alipay.com/mini/053llc?pathHash=d81d3a2a)\n）和 即刻收商品经营 组成。\n\n| 产品 | 费率 |\n| --- | --- |\n| JSAPI支付 | 0.6%~1%。[费率说明](https://opendocs.alipay.com/mini/053llc?pathHash=d81d3a2a#5%20%E8%AE%A1%E8%B4%B9%E6%A8%A1%E5%BC%8F)|\n| 即刻收商品经营 | 0.4% |\n\n\n## 开通和接入流程\n\n### 创作者接入\n\n1. 选择已接入智能收款套件的合作平台。\n2. 在合作平台创建或入驻应用。\n3. 按合作平台提供的流程配置应用的付费触发条件、售卖内容或权益。\n4. 使用平台提供的下单支付、订单管理和权益管理能力完成应用商业化。\n\n创作者独立接入已定向开放，申请获批加入白名单后方可接入，详见[接入指南](https://aipay.alipay.com/docs/vibe-pay/nowpay/direct/nowpay-direct.html)。\n\n### 平台接入\n\n","headingIds":{"0":"智能收款套件产品介绍","14":"产品特色","490":"产品交互","498":"收款方配置商品","772":"消费方购买商品","1058":"典型场景","1125":"快速验证-ai-应用商业模式","1237":"网页与移动应用商业化","1321":"多种收费模式","1519":"商业化基础设施","1677":"准入条件","2313":"结算","2451":"费率","2733":"开通和接入流程","2745":"创作者接入","2976":"平台接入"}}</script>
</article>
</main>
</div>
<aside id="docToc" class="doc-toc" aria-label="文章目录">
<nav class="doc-tocNav" aria-label="文章目录"><a class="docsBackTop" href="#top">返回顶部 ↑</a><ol>
<li class="doc-tocItem doc-tocItem--level0">
<a href="#智能收款套件产品介绍">智能收款套件产品介绍</a>
</li>
<li class="doc-tocItem doc-tocItem--level1">
<a href="#产品特色">产品特色</a>
</li>
<li class="doc-tocItem doc-tocItem--level1">
<a href="#产品交互">产品交互</a>
</li>
<li class="doc-tocItem doc-tocItem--level1">
<a href="#典型场景">典型场景</a>
</li>
<li class="doc-tocItem doc-tocItem--level1">
<a href="#商业化基础设施">商业化基础设施</a>
</li>
<li class="doc-tocItem doc-tocItem--level1">
<a href="#准入条件">准入条件</a>
</li>
<li class="doc-tocItem doc-tocItem--level1">
<a href="#结算">结算</a>
</li>
<li class="doc-tocItem doc-tocItem--level1">
<a href="#费率">费率</a>
</li>
<li class="doc-tocItem doc-tocItem--level1">
<a href="#开通和接入流程">开通和接入流程</a>
</li>
</ol></nav>
</aside>
</div>
</div>
<div class="onboardingRoot" data-docs-login-root="">
<section class="onboardingLayer onboardingLoginLayer" data-onboarding-panel="login" aria-labelledby="docs-login-title" aria-modal="true" role="dialog" hidden="">
<button class="onboardingScrim" type="button" aria-label="登录弹窗遮罩" tabindex="-1"></button>
<div class="loginDialog" role="document">
<button class="onboardingIconClose loginDialogClose" type="button" data-onboarding-close="" aria-label="关闭">
<svg viewBox="0 0 20 20" aria-hidden="true">
<path d="M5.5 5.5 14.5 14.5M14.5 5.5 5.5 14.5"></path>
</svg>
</button>
<div class="loginDialogTitleRow">
<h2 id="docs-login-title">欢迎使用</h2>
<span class="loginAipayLogoFrame">
<svg data-aipay-logo="" class="loginAipayLogoImage" role="img" aria-label="支付宝 AI付" width="81.61" height="26" viewBox="0 0 473 135" fill="none" xmlns="http://www.w3.org/2000/svg">
<g clip-path="url(#aipay-logo-clip)">
<path d="M199.06 112.96C199.06 113.26 198.88 113.5 198.63 113.56C197.77 113.75 196.89 113.76 196.01 113.56C195.76 113.5 195.58 113.25 195.58 112.95V22.09C195.58 21.79 195.76 21.54 196.01 21.49C196.87 21.3 197.75 21.29 198.63 21.49C198.88 21.55 199.06 21.8 199.06 22.1V112.96Z" fill="black"></path>
<path d="M9.54 103.23C9.5 126.54 57.57 135.94 79.93 121.49C84.37 118.53 88.49 115.14 92.26 111.42C91.5 110.91 87.69 108.13 83.3 105.29C80.09 103.21 76.49 101.13 73.99 99.66C47.22 130.56 9.53 122.37 9.53 103.24L9.54 103.23Z" fill="url(#aipay-logo-0)"></path>
<path d="M130.92 21.34H87.92V1.17C87.92 0.52 87.39 0 86.74 0C69.28 0 65.46 4.3 65.46 9.92V21.34H24.63C22.2 21.34 21.13 26.99 21.13 30.97C21.13 31.63 21.64 32.18 22.3 32.18H65.45V46.46H36.86C34.42 46.46 33.35 52.28 33.36 56.13C33.36 56.77 33.89 57.3 34.53 57.3H91.96C90.79 67.55 87.99 76.64 84.09 84.5C91.14 87.83 98.2 91.4 105.63 94.68C114.3 80.74 119.6 64.76 119.7 48.83C119.7 47.53 118.66 46.47 117.36 46.47H117.24H87.93V32.19H128.6C131.03 32.19 132.1 26.77 132.1 22.56C132.1 21.9 131.59 21.35 130.93 21.35L130.92 21.34Z" fill="url(#aipay-logo-1)"></path>
<path d="M144 134.67C154.78 134.67 157.61 121.21 158.11 110.62C158.21 108.55 156.59 106.81 154.52 106.74C125.01 105.82 104.53 94.12 84.08 84.48C106.65 103.85 116.33 134.67 144.01 134.67H144Z" fill="url(#aipay-logo-2)"></path>
<path d="M9.54 103.23C9.54 93.25 20.51 86.06 33.83 86.06C47.15 86.06 61.05 91.96 74 99.66C80.17 103.32 86.25 107.39 92.27 111.43C109.42 122.92 126.06 134.09 142.67 134.66C116.01 133.69 106.28 103.55 84.07 84.5C69.3 77.54 54.55 71.64 36.41 71.64C15.03 71.63 0 85.55 0 103.23C0 105.87 2.14 108 4.77 108C7.4 108 9.54 105.86 9.54 103.23Z" fill="#0079FF"></path>
<path d="M0 103.23C0 120.69 15.38 134.67 36.42 134.67C52.94 134.67 67.65 129.68 79.91 121.5C57.5 135.9 9.54 126.52 9.54 103.23C9.54 100.59 7.4 98.46 4.77 98.46C2.14 98.46 0 100.6 0 103.23Z" fill="url(#aipay-logo-3)"></path>
<path d="M319.73 112.83L299.62 21.34H274.93L229.11 112.83H247.46L285.36 35.05L294.15 76.05H273.81L266.55 91.27H297.1L301.91 112.83H319.73Z" fill="black"></path>
<path d="M405.27 17.99H389.22C377.46 41.73 363.47 50.48 363.47 50.48C363.47 50.48 362.8 57.72 362.36 61.78C368.6 60.11 375.28 54.88 375.28 54.88L367.09 112.86H383.48L393.54 39.25C401.82 29.07 405.26 18 405.26 18L405.27 17.99Z" fill="black"></path>
<path d="M461.72 33.9L463.83 18.67H446.67L444.87 33.71L401.64 33.95L399.99 45.4H443.13L435.74 96.77C435.19 100.24 432.76 101.39 429.55 101.68C426.33 101.97 415.11 101.7 415.11 101.7L413.25 113.09H439.06C445.39 113.09 451.88 107.24 452.39 100.76L459.99 45.41H471.36L472.81 33.9H461.73H461.72Z" fill="black"></path>
<path d="M421.86 56.42H405.44L412.03 83.98H428.51L421.86 56.42Z" fill="black"></path>
<path d="M353.87 21.1H337.44L324.22 112.83H341.64L353.87 21.1Z" fill="black"></path>
</g>
<defs>
<linearGradient id="aipay-logo-0" x1="37.72" y1="130.16" x2="60" y2="91.57" gradientUnits="userSpaceOnUse">
<stop stop-color="#1677FF" stop-opacity="0.8"></stop><stop offset="0.04" stop-color="#1373FF" stop-opacity="0.82"></stop><stop offset="0.2" stop-color="#0A69FF" stop-opacity="0.9"></stop><stop offset="0.39" stop-color="#0462FF" stop-opacity="0.96"></stop><stop offset="0.61" stop-color="#015EFF" stop-opacity="0.99"></stop><stop offset="1" stop-color="#005DFF"></stop>
</linearGradient>
<linearGradient id="aipay-logo-1" x1="65.88" y1="87.66" x2="81.5" y2="-0.94" gradientUnits="userSpaceOnUse">
<stop stop-color="#005DFF"></stop><stop offset="0.08" stop-color="#0A69FF"></stop><stop offset="0.2" stop-color="#1373FF"></stop><stop offset="0.33" stop-color="#1677FF"></stop>
</linearGradient>
<linearGradient id="aipay-logo-2" x1="84.08" y1="109.58" x2="158.11" y2="109.58" gradientUnits="userSpaceOnUse">
<stop offset="0.12" stop-color="#1677FF"></stop><stop offset="0.29" stop-color="#1677FF" stop-opacity="0.85"></stop><stop offset="0.51" stop-color="#1677FF" stop-opacity="0.7"></stop><stop offset="0.7" stop-color="#1677FF" stop-opacity="0.59"></stop><stop offset="0.87" stop-color="#1677FF" stop-opacity="0.52"></stop><stop offset="1" stop-color="#1677FF" stop-opacity="0.5"></stop>
</linearGradient>
<linearGradient id="aipay-logo-3" x1="0" y1="116.56" x2="79.91" y2="116.56" gradientUnits="userSpaceOnUse">
<stop offset="0.37" stop-color="#1677FF"></stop><stop offset="0.56" stop-color="#1677FF" stop-opacity="0.8"></stop><stop offset="0.98" stop-color="#1677FF" stop-opacity="0.67"></stop>
</linearGradient>
<clipPath id="aipay-logo-clip"><rect width="472.8" height="134.67" fill="white"></rect></clipPath>
</defs>
</svg>
</span>
</div>
<div class="loginQrCard" aria-label="支付宝登录">
<div class="loginStatusPanel" data-login-status-panel="" role="status" aria-live="polite">
<span class="loginStatusSpinner" data-login-status-spinner="" aria-hidden="true"></span>
<p class="loginStatusText" data-login-status-text="">正在确认登录状态...</p>
<div class="loginStatusActions" data-login-status-actions="" hidden="">
<button class="loginStatusButton" type="button" data-login-retry="">重试</button>
<button class="loginStatusButton loginStatusButtonSecondary" type="button" data-login-full-logout="" hidden="">刷新登录状态</button>
</div>
</div>
<div class="loginIframePanel" data-login-iframe-panel="" hidden="">
<iframe class="loginIframe" title="支付宝登录" data-login-iframe="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
</div>
</div>
</div>
</section>
</div>
<script src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/navigation-query.7cc52080eaae.js" defer=""></script>
<script src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/docs.c365011b25de.js" defer=""></script>
<script type="module" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/docs-renderer.559141a137c4.js"></script>
<script src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/top-bar-auth-with-inject.c5cb1fcb6f09.js" defer=""></script>
<script type="module" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/navigation-console-fit.736bc992f4ca.js"></script>
<script type="module" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/navigation-highlight.89b3c43891da.js"></script>
<script type="module" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/docs-agent-badge.2c8c55e7969b.js"></script>
<script type="module" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/docs-login.d787b46d076c.js"></script>
<script type="module" src="https://gw.alipayobjects.com/render/p/yuyan/180020010001292425/docs/_assets/assistant-launcher.f704cae6a409.js"></script>
<footer class="siteThemeControl" style="padding:24px" aria-label="网站外观"><label for="site-color-mode">外观</label><select id="site-color-mode" data-site-theme=""><option value="system">跟随系统</option><option value="light">浅色</option><option value="dark">深色</option></select></footer>

</body></html>