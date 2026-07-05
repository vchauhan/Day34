# Day34
Marketing Detective
[marketing-detective.html](https://github.com/user-attachments/files/29670805/marketing-detective.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Marketing Detective</title>
<style>![Uploading Image 05-07-26 at 1.08 PM.png…]()

:root{
  --bg:#141110;
  --bg2:#1b1613;
  --cork:#2a1f16;
  --panel:#1f1a16;
  --paper:#f3e9d6;
  --paper-shadow:rgba(0,0,0,.5);
  --accent:#d97757;
  --accent2:#eb9370;
  --accent-glow:rgba(217,119,87,.55);
  --text:#f0e6da;
  --text-dim:#c9baa6;
  --gold:#e0a458;
  --red-string:#c0392b;
  --pin:#b33;
}
*{box-sizing:border-box;}
html,body{margin:0;padding:0;}
body{
  background:radial-gradient(circle at 20% 10%, #241c17 0%, #14100d 60%, #0e0b09 100%);
  color:var(--text);
  font-family:'Georgia','Times New Roman',serif;
  min-height:100vh;
  overflow-x:hidden;
}
#root{min-height:100vh;position:relative;}

/* subtle noise/paper texture using layered gradients */
.texture-overlay{
  position:fixed;inset:0;pointer-events:none;z-index:0;
  background-image:
    radial-gradient(circle at 10% 20%, rgba(255,255,255,0.02) 0, transparent 40%),
    radial-gradient(circle at 90% 80%, rgba(255,255,255,0.02) 0, transparent 40%),
    repeating-linear-gradient(0deg, rgba(255,255,255,0.008) 0px, transparent 2px, transparent 4px);
  mix-blend-mode:overlay;
}

h1,h2,h3{font-family:'Georgia',serif; letter-spacing:.5px;}
.mono{font-family:'Courier New',monospace;}

.screen{
  position:relative;z-index:1;
  max-width:1200px;margin:0 auto;padding:28px 20px 60px;
  animation:fadeIn .5s ease;
}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px);}to{opacity:1;transform:translateY(0);}}

/* ---------- Header / brand ---------- */
.brand{
  display:flex;align-items:center;justify-content:space-between;
  margin-bottom:24px;
  border-bottom:1px solid rgba(217,119,87,.25);
  padding-bottom:14px;
}
.brand-title{
  font-size:1.6rem;color:var(--accent2);
  text-shadow:0 0 18px var(--accent-glow);
  display:flex;align-items:center;gap:10px;
}
.brand-badge{
  width:38px;height:38px;border-radius:50%;
  background:radial-gradient(circle at 35% 30%, var(--accent2), var(--accent) 60%, #7a3d28 100%);
  box-shadow:0 0 14px var(--accent-glow);
  display:flex;align-items:center;justify-content:center;font-size:1.1rem;
}
.case-tag{
  font-family:'Courier New',monospace;
  color:var(--text-dim);font-size:.85rem;
  background:rgba(0,0,0,.3);padding:6px 12px;border-radius:4px;
  border:1px solid rgba(255,255,255,.08);
}

/* ---------- Buttons ---------- */
button{
  font-family:inherit;cursor:pointer;
}
.btn{
  background:linear-gradient(160deg,var(--accent),#b85c3f);
  color:#1a1210;border:none;padding:12px 26px;border-radius:6px;
  font-size:1rem;font-weight:bold;letter-spacing:.5px;
  box-shadow:0 4px 0 #7a3d28, 0 6px 18px rgba(0,0,0,.4);
  transition:transform .15s ease, box-shadow .15s ease, filter .15s ease;
}
.btn:hover{transform:translateY(-2px);box-shadow:0 6px 0 #7a3d28,0 10px 22px rgba(217,119,87,.35);filter:brightness(1.08);}
.btn:active{transform:translateY(1px);box-shadow:0 2px 0 #7a3d28;}
.btn.secondary{
  background:transparent;color:var(--accent2);
  border:1px solid var(--accent2);box-shadow:none;
}
.btn.secondary:hover{background:rgba(217,119,87,.12);transform:translateY(-2px);}
.btn:disabled{opacity:.35;cursor:not-allowed;transform:none !important;box-shadow:none !important;}

/* ---------- Intro screen ---------- */
.intro-wrap{
  text-align:center;padding:60px 20px;
}
.intro-wrap .badge-lg{
  width:110px;height:110px;border-radius:50%;margin:0 auto 22px;
  background:radial-gradient(circle at 35% 30%,var(--accent2),var(--accent) 55%,#5e2f1f 100%);
  box-shadow:0 0 40px var(--accent-glow), inset 0 0 20px rgba(0,0,0,.3);
  display:flex;align-items:center;justify-content:center;font-size:3rem;
  animation:pulseGlow 3s ease-in-out infinite;
}
@keyframes pulseGlow{0%,100%{box-shadow:0 0 30px var(--accent-glow), inset 0 0 20px rgba(0,0,0,.3);}50%{box-shadow:0 0 55px var(--accent-glow), inset 0 0 20px rgba(0,0,0,.3);}}
.intro-wrap h1{font-size:2.6rem;margin-bottom:6px;color:var(--text);}
.intro-wrap .sub{color:var(--text-dim);font-size:1.1rem;margin-bottom:34px;font-style:italic;}
.intro-card{
  background:var(--panel);border:1px solid rgba(255,255,255,.08);
  border-radius:10px;padding:26px;max-width:640px;margin:0 auto 30px;
  text-align:left;box-shadow:0 10px 30px rgba(0,0,0,.4);
}
.intro-card p{color:var(--text-dim);line-height:1.6;margin:0 0 10px;}
.intro-card ol{color:var(--text-dim);line-height:1.8;padding-left:22px;}
.intro-card li b{color:var(--accent2);}

/* ---------- Case assignment / folder ---------- */
.folder{
  background:var(--paper);color:#2b2016;border-radius:4px 12px 12px 4px;
  padding:30px 34px;position:relative;max-width:760px;margin:0 auto;
  box-shadow:0 20px 45px rgba(0,0,0,.55);
  transform:rotate(-.4deg);
  font-family:'Courier New',monospace;
  animation:dropIn .6s cubic-bezier(.2,.9,.3,1.2);
}
@keyframes dropIn{from{opacity:0;transform:translateY(-40px) rotate(-2deg);}to{opacity:1;transform:translateY(0) rotate(-.4deg);}}
.folder::before{
  content:"";position:absolute;top:-14px;left:24px;width:130px;height:26px;
  background:var(--paper);border-radius:4px 4px 0 0;
}
.folder .stamp{
  position:absolute;top:22px;right:30px;border:3px solid #a13a2b;color:#a13a2b;
  padding:6px 14px;border-radius:4px;transform:rotate(8deg);font-weight:bold;
  font-size:.85rem;letter-spacing:2px;opacity:.85;
}
.folder h2{margin:0 0 14px;font-family:'Courier New',monospace;letter-spacing:1px;}
.folder .field{margin-bottom:10px;font-size:.95rem;line-height:1.5;}
.folder .field b{display:inline-block;min-width:150px;color:#5a3d24;}
.folder .redacted{background:#2b2016;color:#2b2016;padding:0 6px;border-radius:2px;}

/* ---------- Corkboard / Investigation ---------- */
.corkboard{
  background:
    radial-gradient(circle at 20% 20%, rgba(0,0,0,.15), transparent 60%),
    repeating-radial-gradient(circle at 0 0, rgba(0,0,0,0.05) 0, transparent 3px),
    var(--cork);
  border-radius:12px;padding:26px;
  box-shadow:inset 0 0 60px rgba(0,0,0,.55), 0 10px 30px rgba(0,0,0,.5);
  position:relative;min-height:520px;
  border:10px solid #1a130c;
}
.board-grid{
  display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));
  gap:22px;
}
.evidence-card{
  background:var(--paper);color:#2b2016;padding:16px 16px 20px;
  border-radius:2px;position:relative;cursor:grab;
  box-shadow:3px 6px 14px rgba(0,0,0,.45);
  transform:rotate(var(--rot,0deg));
  transition:transform .2s ease, box-shadow .2s ease;
  font-size:.85rem;line-height:1.45;
  user-select:none;
}
.evidence-card:hover{
  transform:rotate(0deg) scale(1.035) translateY(-4px);
  box-shadow:5px 12px 26px rgba(0,0,0,.6), 0 0 16px var(--accent-glow);
  z-index:5;
}
.evidence-card.dragging{opacity:.5;}
.evidence-card .pin{
  position:absolute;top:-10px;left:50%;transform:translateX(-50%);
  width:16px;height:16px;border-radius:50%;
  background:radial-gradient(circle at 35% 30%, #ff6b57, var(--pin));
  box-shadow:0 3px 5px rgba(0,0,0,.5);
}
.evidence-card h4{
  margin:4px 0 8px;font-size:.8rem;text-transform:uppercase;letter-spacing:1px;
  color:#7a3d24;border-bottom:1px dashed #c9b389;padding-bottom:6px;
}
.evidence-card .tag{
  display:inline-block;margin-top:8px;font-size:.68rem;letter-spacing:.5px;
  text-transform:uppercase;background:#2b2016;color:var(--paper);
  padding:2px 8px;border-radius:10px;
}
.evidence-card.examined{
  box-shadow:5px 12px 26px rgba(0,0,0,.6), 0 0 20px var(--accent-glow);
}
.evidence-card.examined::after{
  content:"✓ EXAMINED";position:absolute;bottom:6px;right:8px;
  font-size:.65rem;letter-spacing:1px;color:#2e7d32;font-weight:bold;
  font-family:'Courier New',monospace;
}
.string-svg{position:absolute;inset:0;width:100%;height:100%;pointer-events:none;z-index:0;}

/* sticky note variant */
.evidence-card.sticky{
  background:var(--gold);color:#3a2a10;
}
.evidence-card.sticky h4{border-bottom:1px dashed rgba(0,0,0,.25);color:#5a3d10;}

/* ---------- Progress ---------- */
.progress-wrap{
  margin:20px 0 26px;
}
.progress-label{
  display:flex;justify-content:space-between;font-size:.85rem;color:var(--text-dim);
  margin-bottom:6px;font-family:'Courier New',monospace;
}
.progress-bar{
  height:10px;background:rgba(255,255,255,.06);border-radius:6px;overflow:hidden;
  border:1px solid rgba(255,255,255,.08);
}
.progress-fill{
  height:100%;background:linear-gradient(90deg,var(--accent),var(--accent2));
  box-shadow:0 0 10px var(--accent-glow);
  transition:width .5s ease;
}

/* ---------- Data panels (metrics, comments, socials) ---------- */
.panel-grid{
  display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:18px;margin-top:18px;
}
.data-panel{
  background:var(--panel);border:1px solid rgba(255,255,255,.08);
  border-radius:10px;padding:18px 20px;box-shadow:0 8px 22px rgba(0,0,0,.35);
}
.data-panel h3{
  color:var(--accent2);font-size:1rem;margin:0 0 12px;
  display:flex;align-items:center;gap:8px;
  border-bottom:1px solid rgba(255,255,255,.08);padding-bottom:8px;
}
.metric-row{display:flex;justify-content:space-between;font-size:.9rem;padding:6px 0;color:var(--text-dim);border-bottom:1px dotted rgba(255,255,255,.08);}
.metric-row b{color:var(--text);}
.bar-row{margin:10px 0;}
.bar-row .lbl{font-size:.78rem;color:var(--text-dim);margin-bottom:4px;display:flex;justify-content:space-between;}
.bar-track{height:8px;background:rgba(255,255,255,.06);border-radius:5px;overflow:hidden;}
.bar-fill{height:100%;background:linear-gradient(90deg,var(--accent),var(--gold));border-radius:5px;width:0;transition:width 1s ease;}
.comment-item{
  font-style:italic;color:var(--text-dim);font-size:.87rem;
  padding:8px 0;border-bottom:1px dashed rgba(255,255,255,.08);
}
.comment-item:last-child{border-bottom:none;}
.comment-item::before{content:"“ ";color:var(--accent2);font-style:normal;}

/* ---------- Case file top summary ---------- */
.case-header{
  display:flex;flex-wrap:wrap;gap:14px;margin-bottom:18px;
}
.chip{
  background:rgba(217,119,87,.12);border:1px solid rgba(217,119,87,.35);
  color:var(--accent2);padding:6px 14px;border-radius:20px;font-size:.82rem;
  font-family:'Courier New',monospace;
}

/* ---------- Solve panel ---------- */
.solve-panel{
  background:var(--panel);border:1px solid rgba(255,255,255,.1);
  border-radius:12px;padding:26px;margin-top:26px;box-shadow:0 10px 30px rgba(0,0,0,.4);
}
.option-list{display:flex;flex-direction:column;gap:12px;margin-top:16px;}
.option-btn{
  background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.12);
  color:var(--text);padding:14px 16px;border-radius:8px;text-align:left;
  font-size:.92rem;transition:all .18s ease;line-height:1.4;
}
.option-btn:hover{border-color:var(--accent2);background:rgba(217,119,87,.08);transform:translateX(4px);}
.option-btn.selected{border-color:var(--accent);background:rgba(217,119,87,.14);box-shadow:0 0 14px var(--accent-glow);}
.option-btn.correct{border-color:#2e7d32;background:rgba(46,125,50,.18);}
.option-btn.wrong{border-color:#a13a2b;background:rgba(161,58,43,.18);}

/* ---------- Case closed ---------- */
.closed-wrap{text-align:center;padding:60px 10px;}
.stamp-big{
  display:inline-block;border:6px solid var(--accent);color:var(--accent);
  padding:14px 40px;font-size:2.4rem;font-weight:bold;letter-spacing:4px;
  border-radius:8px;transform:rotate(-6deg) scale(0);
  text-shadow:0 0 20px var(--accent-glow);
  animation:stampIn .5s cubic-bezier(.3,1.7,.4,1) forwards, flicker 2s ease-in-out 0.6s infinite;
}
@keyframes stampIn{to{transform:rotate(-6deg) scale(1);}}
@keyframes flicker{0%,100%{opacity:1;}50%{opacity:.85;}}
.closed-wrap .verdict{margin-top:26px;font-size:1.15rem;color:var(--text-dim);}
.confetti-dot{position:absolute;border-radius:50%;animation:fall linear forwards;}
@keyframes fall{to{transform:translateY(70vh) rotate(360deg);opacity:0;}}

/* ---------- Learning report ---------- */
.report-card{
  background:var(--panel);border:1px solid rgba(255,255,255,.1);border-radius:12px;
  padding:24px;margin-bottom:18px;box-shadow:0 8px 24px rgba(0,0,0,.35);
}
.report-card h3{color:var(--accent2);margin-top:0;}
.report-card ul{color:var(--text-dim);line-height:1.7;padding-left:20px;}
.score-ring-wrap{display:flex;align-items:center;gap:24px;flex-wrap:wrap;}

/* ---------- Chart ---------- */
.chart-wrap{margin-top:10px;}
svg text{font-family:'Courier New',monospace;}

/* footer nav */
.nav-row{display:flex;justify-content:space-between;align-items:center;margin-top:26px;flex-wrap:wrap;gap:12px;}

/* scrollbars */
::-webkit-scrollbar{width:10px;}
::-webkit-scrollbar-thumb{background:var(--accent);border-radius:5px;}
::-webkit-scrollbar-track{background:var(--bg2);}

@media (max-width:640px){
  .intro-wrap h1{font-size:2rem;}
  .folder{padding:20px;}
  .folder .field b{min-width:110px;display:block;}
}
</style>
</head>
<body>
<div class="texture-overlay"></div>
<div id="root"></div>

<script>
/* =====================================================================
   MARKETING DETECTIVE — vanilla JS implementation
   (Chosen over React/Babel-CDN to guarantee 100% reliable standalone
   execution with zero network dependency and no JSX transpile risk.)
   ===================================================================== */

/* ---------------------- CASE DATA ---------------------- */
const CASES = [
{
  company:"LumaBrew Coffee Co.",
  industry:"Food & Beverage (D2C)",
  objective:"Drive trial of new Cold Brew line among young professionals in metro cities.",
  audience:"Urban professionals, 24–34, health-conscious, active on Instagram & YouTube.",
  channels:["Instagram Ads","Influencer Seeding","YouTube Pre-roll","In-store Sampling"],
  budget:[["Influencer Seeding",45],["Instagram Ads",30],["YouTube Pre-roll",15],["In-store Sampling",10]],
  metrics:{reach:"2.4M",ctr:"0.31%",engagement:"1.2%",conversions:"3,100",sales:"₹18.6L"},
  comments:["Saw it everywhere but forgot what it was called by the time I got to the store.",
    "The influencer clearly didn't even like coffee, felt so fake.",
    "Ad was cute but I have no idea where to actually buy this."],
  social:[["Instagram",78],["YouTube",52],["Twitter/X",21],["Facebook",14]],
  mistake:"Over-indexed spend on broad-reach influencer seeding with no clear call-to-action or purchase path, causing high awareness but poor conversion.",
  clues:[
    "CTR is extremely low (0.31%) despite massive reach — awareness isn't converting to interest.",
    "Customer comments repeatedly mention forgetting the brand name or not knowing where to buy.",
    "45% of budget went to influencers with no trackable link, promo code, or retail tie-in."
  ],
  explanation:"The campaign generated broad reach but failed at the crucial 'last mile' — turning attention into action. Influencers were chosen for follower count, not niche relevance or CTA discipline, and no unique promo codes or store locators were embedded, so top-of-funnel excitement evaporated before purchase.",
  improvements:[
    "Give every influencer a unique trackable promo code and swipe-up/link-in-bio CTA.",
    "Shift 15–20% of influencer budget into retargeting ads that drive site/store visits.",
    "Add a store-locator or 'buy now' sticker directly in influencer content."
  ]
},
{
  company:"NimbusFit Wearables",
  industry:"Consumer Electronics / Fitness Tech",
  objective:"Launch new smartwatch model and outsell competitor flagship in Q4.",
  audience:"Fitness enthusiasts, 22–40, tech-savvy, comparison shoppers.",
  channels:["Google Search Ads","Comparison Blog SEO","Facebook Ads","Email Retargeting"],
  budget:[["Facebook Ads",40],["Google Search Ads",25],["Email Retargeting",20],["Comparison Blog SEO",15]],
  metrics:{reach:"1.1M",ctr:"1.8%",engagement:"4.4%",conversions:"6,700",sales:"₹2.1Cr"},
  comments:["Compared it to the competitor and honestly the ad didn't mention battery life at all, which is my #1 concern.",
    "Good price point mentioned but nothing about health sensors.",
    "Clicked because of a discount code that turned out to be expired."],
  social:[["Facebook",64],["Instagram",58],["YouTube",30],["Twitter/X",19]],
  mistake:"Messaging emphasized price competitiveness while ignoring the top three purchase-decision factors (battery life, sensors, app ecosystem) that this audience actually researches before buying.",
  clues:[
    "Engagement (4.4%) is healthy but sales lag conversions expected from that volume — people click but hesitate at decision stage.",
    "Multiple comments cite missing specs (battery, sensors) as the reason for hesitation.",
    "An expired discount code was still live in ad creative, damaging trust at the final step."
  ],
  explanation:"The campaign optimized for clicks with price-led hooks but never addressed the rational, spec-driven decision criteria this audience uses before a big-ticket purchase. Combined with a broken promo code, trust eroded exactly at the conversion moment.",
  improvements:[
    "Rebuild ad creative around top 3 researched specs: battery life, sensors, ecosystem compatibility.",
    "Audit and refresh all promo codes weekly; add expiry countdown for urgency instead of dead codes.",
    "Add comparison-table style creative directly addressing competitor flagship spec-for-spec."
  ]
},
{
  company:"Verdant & Vine Skincare",
  industry:"Beauty & Personal Care",
  objective:"Build brand awareness for a new 'clean beauty' serum line among Gen Z.",
  audience:"Gen Z, 18–24, ingredient-conscious, TikTok-native.",
  channels:["TikTok Ads","UGC Campaign","Influencer Unboxing","Website Landing Page"],
  budget:[["TikTok Ads",35],["Influencer Unboxing",35],["UGC Campaign",20],["Website Landing Page",10]],
  metrics:{reach:"3.8M",ctr:"2.6%",engagement:"7.9%",conversions:"2,050",sales:"₹9.4L"},
  comments:["Loved the videos but the website took forever to load on my phone.",
    "Added to cart, page glitched, gave up.",
    "Wanted to see ingredient list but couldn't find it easily on site."],
  social:[["TikTok",92],["Instagram",71],["YouTube",22]],
  mistake:"Strong upper-funnel creative drove massive engagement, but a slow, unoptimized mobile landing page created a conversion bottleneck right when purchase intent peaked.",
  clues:[
    "CTR (2.6%) and engagement (7.9%) are excellent — the creative clearly worked.",
    "Conversions are disproportionately low relative to reach and engagement — a funnel leak exists after the click.",
    "Comments specifically cite slow load times and cart glitches on mobile."
  ],
  explanation:"This is a classic top-of-funnel win, bottom-of-funnel failure. The creative and targeting were excellent for a TikTok-native Gen Z audience, but the website wasn't built mobile-first, so the campaign essentially paid to send eager buyers to a broken door.",
  improvements:[
    "Run a mobile page-speed audit and compress hero assets/scripts before next campaign.",
    "Add ingredient list directly on product card, not buried in a tab.",
    "Implement a lightweight one-page mobile checkout to reduce cart abandonment."
  ]
},
{
  company:"TrailBound Outdoor Gear",
  industry:"Outdoor & Apparel Retail",
  objective:"Increase sales of new hiking boot line ahead of monsoon season.",
  audience:"Outdoor hobbyists, 28–45, value durability and reviews.",
  channels:["YouTube Reviews Sponsorship","Google Shopping Ads","Retargeting Display","Email Newsletter"],
  budget:[["Google Shopping Ads",38],["YouTube Reviews Sponsorship",30],["Retargeting Display",22],["Email Newsletter",10]],
  metrics:{reach:"860K",ctr:"1.2%",engagement:"3.0%",conversions:"4,400",sales:"₹1.4Cr"},
  comments:["Bought a size too small because the size chart on the ad landing page was for US sizes only, confusing.",
    "Great boots but had to return because sizing was off.",
    "Wish the video reviewer had shown wide-feet fit."],
  social:[["YouTube",66],["Instagram",34],["Facebook",29]],
  mistake:"The campaign drove strong purchase intent and conversions, but ignored a critical friction/return-risk factor — inconsistent, single-region sizing information — leading to a hidden post-purchase failure that damages long-term trust and margins.",
  clues:[
    "Sales figures look strong on paper, but this masks a downstream problem not visible in top-line metrics.",
    "Comments repeatedly cite sizing confusion and returns due to unclear size charts.",
    "Landing page only displayed US sizing despite the target audience being in a region using different standards."
  ],
  explanation:"On the surface this campaign looks like a success — high conversions and sales. But marketing success isn't just about the click and the sale; it's about the entire customer journey. A regionally mismatched size chart created returns and dissatisfaction that will show up later as refunds, bad reviews, and lower repeat-purchase rate.",
  improvements:[
    "Add a localized, multi-standard size chart directly on the product and landing pages.",
    "Include a short 'fit guide' clip in the sponsored YouTube review addressing width/fit variations.",
    "Track post-purchase return rate as a core campaign KPI, not just conversions and sales."
  ]
},
{
  company:"Bright Nest Home Insurance",
  industry:"Insurance / FinTech",
  objective:"Generate qualified leads for a new home-insurance bundle among first-time homeowners.",
  audience:"First-time homeowners, 27–38, price-sensitive but risk-aware.",
  channels:["Google Search Ads","LinkedIn Ads","Content Marketing (Blog)","Webinar"],
  budget:[["Google Search Ads",45],["LinkedIn Ads",25],["Content Marketing (Blog)",20],["Webinar",10]],
  metrics:{reach:"420K",ctr:"3.1%",engagement:"2.2%",conversions:"890",sales:"₹0 (Leads only)"},
  comments:["Filled the form and never got a call back.",
    "Asked a question on the webinar chat and no one responded.",
    "Followed up twice by email with no reply — gave up and went with a competitor."],
  social:[["LinkedIn",40],["Facebook",18],["Instagram",9]],
  mistake:"Excellent lead generation was undermined by a broken or slow sales follow-up process, meaning marketing dollars produced interest that the business failed to capture.",
  clues:[
    "CTR (3.1%) is very strong for this industry, showing the ad targeting and messaging worked well.",
    "Multiple comments describe leads never receiving a follow-up call or email response.",
    "No sales/CRM automation or SLA for lead response time is mentioned anywhere in campaign setup."
  ],
  explanation:"This case illustrates that marketing and sales are one continuous system. The campaign itself was well targeted and cost-efficient at generating interest, but without a fast, reliable lead-to-sales handoff, all that interest went cold — a classic 'marketing works, sales drops it' failure that looks like a marketing problem but is really a process gap.",
  improvements:[
    "Implement a CRM with an automatic lead-routing rule and a 5-minute response SLA.",
    "Set up an instant auto-reply confirming receipt while a human follows up within the hour.",
    "Track lead-to-close conversion rate as a shared marketing+sales KPI, not just lead volume."
  ]
},
{
  company:"PixelPantry Meal Kits",
  industry:"Food Delivery / Subscription",
  objective:"Boost first-month subscription sign-ups via a limited-time discount push.",
  audience:"Busy young families and professionals, 25–40, convenience-driven.",
  channels:["Podcast Ads","Facebook Ads","Referral Program","Influencer Discount Codes"],
  budget:[["Facebook Ads",40],["Podcast Ads",25],["Influencer Discount Codes",25],["Referral Program",10]],
  metrics:{reach:"1.6M",ctr:"1.5%",engagement:"2.8%",conversions:"5,200",sales:"₹78L (1st month)"},
  comments:["Loved the 60% off first box, but the second box was full price so I cancelled immediately.",
    "Felt tricked, the discount made it seem way cheaper long-term than it actually is.",
    "Cancelled before the second delivery, wasn't worth it at full price."],
  social:[["Instagram",55],["Facebook",47],["TikTok",20]],
  mistake:"The campaign optimized purely for first-purchase conversion using an aggressive discount, attracting deal-seekers rather than genuinely interested long-term subscribers, resulting in high churn right after month one.",
  clues:[
    "First-month sales are impressive, but the metric set doesn't track retention or second-month renewal at all.",
    "Comments consistently describe cancelling immediately after the discount period ended.",
    "The offending discount (60% off) is disproportionately large, signaling deal-seeking rather than loyalty was incentivized."
  ],
  explanation:"This is a 'vanity metric' trap: first-month sales look outstanding, but the campaign was built to attract price-sensitive, one-time users rather than durable subscribers. Because retention/churn wasn't part of the campaign's KPI set, the true (poor) performance was invisible until customers started cancelling.",
  improvements:[
    "Set customer lifetime value (LTV) and 3-month retention as primary campaign KPIs, not first-month sign-ups.",
    "Reduce discount depth and instead offer value-adds (free recipe box, no delivery fee) to attract quality-focused users.",
    "Send a value-reinforcement email/SMS sequence before the discount period ends to justify full price."
  ]
},
{
  company:"Solstice Sunglasses",
  industry:"Fashion Accessories / D2C",
  objective:"Drive holiday season sales for a limited-edition eyewear collection.",
  audience:"Fashion-forward shoppers, 20–35, impulse-buy prone, mobile-first.",
  channels:["Instagram Shopping Ads","Pinterest Ads","SMS Marketing","Retargeting"],
  budget:[["Instagram Shopping Ads",50],["Retargeting",25],["Pinterest Ads",15],["SMS Marketing",10]],
  metrics:{reach:"2.9M",ctr:"2.1%",engagement:"5.5%",conversions:"7,300",sales:"₹1.9Cr"},
  comments:["Ordered two weeks before Christmas and it still hasn't arrived, missed the gift.",
    "Customer support said 'high demand' caused delays but never gave a new delivery date.",
    "Great product but the shipping experience ruined it for a gift purchase."],
  social:[["Instagram",88],["Pinterest",61],["TikTok",33]],
  mistake:"Marketing successfully drove demand beyond what fulfillment and logistics could support, and the campaign made no adjustment (shipping-deadline messaging, inventory caps, or expectation-setting) as capacity was exceeded.",
  clues:[
    "Every top-funnel and conversion metric looks excellent — this is not a targeting or creative problem.",
    "Comments cluster specifically around delayed shipping during a gift-giving season.",
    "No 'order by X date for holiday delivery' messaging appears anywhere in the campaign's creative or emails."
  ],
  explanation:"Marketing and operations must move in lockstep, especially during peak seasons. The campaign generated more demand than the fulfillment pipeline could handle, and because there was no shipping-deadline messaging to manage expectations or throttle late orders, customer satisfaction collapsed right when the product mattered most — as a gift.",
  improvements:[
    "Add clear 'order by' shipping-deadline banners as the holiday date approaches.",
    "Coordinate marketing spend pacing with real-time inventory/fulfillment capacity.",
    "Proactively email affected customers with real delay updates instead of generic 'high demand' messaging."
  ]
},
{
  company:"Northline Bank — SmartSave Account",
  industry:"Banking / FinTech",
  objective:"Acquire new digital savings account customers among young earners.",
  audience:"First-jobbers, 22–29, digital-first, comparing interest rates.",
  channels:["YouTube Ads","Google Search Ads","Referral Bonus","App Store Ads"],
  budget:[["Google Search Ads",35],["YouTube Ads",30],["App Store Ads",20],["Referral Bonus",15]],
  metrics:{reach:"1.3M",ctr:"1.9%",engagement:"2.1%",conversions:"3,900 sign-ups",sales:"1,050 funded accounts"},
  comments:["Signed up in 2 minutes but the KYC video verification kept failing, gave up after 3 tries.",
    "App crashed during document upload step.",
    "Interesting offer but I never actually finished opening the account."],
  social:[["YouTube",45],["Instagram",22],["Facebook",19]],
  mistake:"A large gap between sign-ups (3,900) and funded accounts (1,050) reveals the marketing drove strong intent, but a broken onboarding/KYC flow inside the app caused massive drop-off before value was ever delivered.",
  clues:[
    "There's a huge drop-off between 'sign-ups' and 'funded accounts' — roughly 73% never completed onboarding.",
    "Comments specifically describe KYC verification and document upload failures.",
    "None of the campaign spend or creative addresses or even mentions the onboarding experience."
  ],
  explanation:"This is a product-marketing disconnect: the campaign successfully convinced people to start opening an account, but a technical failure in the KYC/verification flow — entirely outside marketing's usual scope — quietly destroyed most of that hard-won intent before it turned into a funded customer.",
  improvements:[
    "Partner with product team to fix KYC verification reliability before scaling acquisition spend further.",
    "Track full-funnel conversion (sign-up → verified → funded) as the core campaign KPI, not just sign-ups.",
    "Add an in-app nudge/support chat that triggers automatically after 2 failed verification attempts."
  ]
},
{
  company:"GreenGrid Solar Solutions",
  industry:"Renewable Energy / Home Services",
  objective:"Generate installation consultation bookings for residential solar panels.",
  audience:"Homeowners, 35–55, motivated by long-term cost savings and sustainability.",
  channels:["Facebook Lead Ads","Local SEO","Community Events","Direct Mail"],
  budget:[["Facebook Lead Ads",50],["Local SEO",20],["Direct Mail",20],["Community Events",10]],
  metrics:{reach:"310K",ctr:"1.4%",engagement:"1.9%",conversions:"640 bookings",sales:"92 installations"},
  comments:["Booked a consultation but the rep quoted a price double what the ad implied.",
    "Felt like bait-and-switch, the '₹0 down' headline had a lot of fine print.",
    "Cancelled after realizing the real cost structure wasn't what was advertised."],
  social:[["Facebook",50],["Instagram",24],["Nextdoor/Local",18]],
  mistake:"The ad's headline offer ('₹0 down') created a pricing expectation that didn't match the real quote homeowners received in consultation, causing high booking volume but very low close rate due to a trust breach.",
  clues:[
    "Bookings-to-installation conversion is extremely low (about 14%) despite decent ad performance.",
    "Comments describe a mismatch between advertised pricing and the actual consultation quote.",
    "The '₹0 down' headline is not paired with any visible fine print or financing explanation in the ad itself."
  ],
  explanation:"When advertised terms don't match the real offer revealed later in the sales process, prospects feel misled — even if the fine print is technically accurate. This erodes trust exactly at the highest-stakes moment (a big home investment decision), tanking close rates regardless of how many bookings the ad generates.",
  improvements:[
    "Rewrite ad copy to clearly summarize the financing structure, not just the headline hook.",
    "Align marketing and sales on one consistent pricing narrative before launching the next flight.",
    "Add a short cost-transparency explainer video on the landing page prior to booking."
  ]
},
{
  company:"Kettlebright Toys",
  industry:"Children's Products / E-commerce",
  objective:"Drive pre-orders for a new STEM building-block set ahead of holiday season.",
  audience:"Parents of children 6–12, values educational products, active on Facebook.",
  channels:["Facebook Ads","Parenting Blogger Partnerships","Amazon Ads","Email List"],
  budget:[["Facebook Ads",45],["Amazon Ads",25],["Parenting Blogger Partnerships",20],["Email List",10]],
  metrics:{reach:"980K",ctr:"2.0%",engagement:"3.6%",conversions:"2,300 pre-orders",sales:"₹41L"},
  comments:["Pre-ordered in October, still don't have a ship date in December.",
    "Asked support for updates three times, got the same copy-paste response.",
    "Regret pre-ordering, would've rather bought something available now."],
  social:[["Facebook",70],["Pinterest",28],["Instagram",25]],
  mistake:"The campaign successfully created demand for a pre-order model, but failed to pair it with clear, ongoing shipment-timeline communication, leaving customers anxious and frustrated during a long wait with no updates.",
  clues:[
    "Pre-order conversions and sales figures both look strong, so the core offer clearly resonated.",
    "Comments focus heavily on lack of shipping updates and repetitive, unhelpful support replies.",
    "No post-purchase email sequence or timeline tracker is mentioned anywhere in the campaign plan."
  ],
  explanation:"Pre-order campaigns carry an implicit promise: 'we'll keep you informed while you wait.' This campaign nailed demand generation but ignored the post-purchase communication plan entirely, turning excited early adopters into frustrated, anxious customers — a reputational risk right before the busiest shopping season.",
  improvements:[
    "Build an automated pre-order email sequence with real milestone updates (production, shipping, delivery).",
    "Add a live order-status tracker on the account page instead of relying on support tickets.",
    "Train support with real-time inventory/shipping data instead of generic scripted replies."
  ]
},
{
  company:"UrbanRoots Vertical Farms",
  industry:"Agri-Tech / Grocery",
  objective:"Grow subscription base for a farm-to-door fresh produce box.",
  audience:"Health-conscious urban households, 28–45, willing to pay premium for freshness.",
  channels:["Instagram Ads","Local Radio","Farmers Market Sampling","Referral Program"],
  budget:[["Instagram Ads",40],["Local Radio",20],["Farmers Market Sampling",25],["Referral Program",15]],
  metrics:{reach:"540K",ctr:"1.6%",engagement:"3.3%",conversions:"1,850 sign-ups",sales:"₹22L (Month 1)"},
  comments:["The box I got had wilted lettuce and a bruised tomato, not what the ads showed.",
    "Photos looked so fresh and vibrant, reality was disappointing.",
    "Cancelled after the first box, didn't match expectations at all."],
  social:[["Instagram",62],["Facebook",30],["YouTube",12]],
  mistake:"Ad creative used idealized, highly-styled produce photography that set unrealistic expectations, creating a stark gap between marketing promise and actual product experience that damaged trust immediately after the first delivery.",
  clues:[
    "Sign-up numbers are healthy, showing the creative was compelling enough to convert.",
    "Comments specifically call out a mismatch between ad photography and the actual product received.",
    "No customer photos or unedited product shots are used anywhere in the campaign's creative set."
  ],
  explanation:"Aspirational photography can drive clicks, but when the real product consistently fails to match it, the disappointment happens at the worst possible moment — the very first delivery, when trust is most fragile. This kind of expectation gap causes fast churn even when the underlying product is otherwise decent.",
  improvements:[
    "Use authentic, lightly-edited product photography that reflects realistic quality variation.",
    "Set clear quality-control checks before dispatch to reduce wilted/bruised produce incidents.",
    "Include a 'freshness guarantee' replacement policy prominently in first-box communication."
  ]
},
{
  company:"Ferro & Finch Furniture",
  industry:"Home Furnishing / E-commerce",
  objective:"Increase online sales of a new modular sofa line.",
  audience:"Urban renters and first-time apartment owners, 24–34, space-constrained.",
  channels:["Pinterest Ads","Instagram Ads","Google Shopping","Retargeting"],
  budget:[["Google Shopping",35],["Instagram Ads",30],["Pinterest Ads",25],["Retargeting",10]],
  metrics:{reach:"1.05M",ctr:"1.7%",engagement:"2.9%",conversions:"1,240",sales:"₹86L"},
  comments:["Ordered the 3-seater, arrived and it was way bigger than my living room, wish there'd been a size guide.",
    "No way to visualize how it'd fit in a small apartment before buying.",
    "Returned it, too big, wasted a lot of time and delivery hassle."],
  social:[["Pinterest",58],["Instagram",49],["Facebook",21]],
  mistake:"The campaign targeted space-constrained renters but never addressed the single biggest purchase anxiety for that audience — whether the furniture will actually fit — resulting in high-cost returns and buyer's remorse.",
  clues:[
    "Conversions and sales look solid at first glance, but return-related costs aren't reflected in these top-line numbers.",
    "Comments consistently mention size/fit surprises after delivery.",
    "No AR-preview, room-fit calculator, or dimension-comparison tool appears anywhere in the funnel."
  ],
  explanation:"For space-constrained furniture buyers, 'will it fit' is the number one purchase anxiety — arguably more important than style or price. By not addressing this directly in the campaign or on the product page, the brand generated purchases that were likely to be reversed, hiding a costly returns problem behind healthy-looking sales figures.",
  improvements:[
    "Add a simple room-fit size comparison tool (e.g., 'about the size of a queen mattress') to product pages.",
    "Feature real small-apartment room shots in ad creative, not just showroom photography.",
    "Track and report return rate alongside sales as a core success metric for furniture campaigns."
  ]
},
{
  company:"Momentum Sports Nutrition",
  industry:"Health & Wellness / Supplements",
  objective:"Launch a new plant-based protein powder to compete with dairy-based leaders.",
  audience:"Vegan and lactose-intolerant fitness enthusiasts, 20–38.",
  channels:["Instagram Ads","Gym Partnerships","YouTube Fitness Influencers","Email"],
  budget:[["YouTube Fitness Influencers",40],["Instagram Ads",30],["Gym Partnerships",20],["Email",10]],
  metrics:{reach:"1.7M",ctr:"1.3%",engagement:"3.8%",conversions:"3,050",sales:"₹64L"},
  comments:["Taste was chalky and not what the influencer described as 'smooth and creamy'.",
    "Influencer clearly used a different flavor than the one being advertised.",
    "Bought based on the review, disappointed by taste, won't repurchase."],
  social:[["YouTube",70],["Instagram",55],["Twitter/X",18]],
  mistake:"Influencer content described flavor and texture attributes for a different product variant than what was actually being promoted, creating a mismatch between promised and delivered sensory experience.",
  clues:[
    "First-purchase conversions are decent, but comments suggest a major repeat-purchase risk.",
    "Multiple comments specifically call out a taste/texture description mismatch tied to influencer content.",
    "No product-variant tagging or disclosure appears in the influencer briefs reviewed for the campaign."
  ],
  explanation:"In supplements, taste and texture are core to repeat purchase, arguably more than any spec sheet. Because influencer briefs didn't clearly specify which flavor/variant to review, several influencers described an unrelated variant's qualities, setting up new buyers for disappointment the moment they opened the product.",
  improvements:[
    "Standardize influencer briefs to explicitly name the flavor/variant being reviewed and sampled.",
    "Send influencers the exact retail SKU, not a sample formulation, to review.",
    "Add flavor-specific customer ratings on the product page so buyers set accurate taste expectations."
  ]
},
{
  company:"Haven & Co. Co-working Spaces",
  industry:"Commercial Real Estate / B2B Services",
  objective:"Fill new co-working locations with monthly membership sign-ups.",
  audience:"Freelancers and small startup teams, 25–40, cost- and community-conscious.",
  channels:["LinkedIn Ads","Google Search Ads","Local Partnerships","Referral Program"],
  budget:[["LinkedIn Ads",40],["Google Search Ads",30],["Local Partnerships",20],["Referral Program",10]],
  metrics:{reach:"260K",ctr:"2.4%",engagement:"2.0%",conversions:"410 tour bookings",sales:"85 memberships"},
  comments:["Booked a tour but no one confirmed the time, showed up and the space was locked.",
    "Tour guide didn't know pricing details and had to 'check with someone'.",
    "Wasted a lunch break driving there for nothing."],
  social:[["LinkedIn",48],["Instagram",20],["Facebook",14]],
  mistake:"Strong top-of-funnel performance (tour bookings) was undermined by poor on-site execution and staff readiness, causing prospective members to have a frustrating first physical touchpoint with the brand.",
  clues:[
    "Tour-booking-to-membership conversion is very low (about 21%) despite solid ad-driven booking volume.",
    "Comments describe missed confirmations, locked locations, and under-informed staff during tours.",
    "No confirmation email/SMS system or tour-readiness checklist is referenced anywhere in the campaign process."
  ],
  explanation:"For a service business, the marketing funnel doesn't end at the booking — it ends at the in-person experience. Ads successfully drove interest and bookings, but the absence of confirmation systems and staff readiness turned promising leads into frustrated no-shows and lost memberships at the most critical moment: the first real-world impression.",
  improvements:[
    "Implement automated booking confirmations with reminders 24 hours and 1 hour before the tour.",
    "Create a staff tour-readiness checklist covering pricing, availability, and space access.",
    "Follow up every tour (attended or missed) within 2 hours with next steps or rescheduling options."
  ]
},
{
  company:"Wanderloop Travel App",
  industry:"Travel & Tourism / App",
  objective:"Increase app downloads and bookings for a new AI trip-planning feature.",
  audience:"Millennial travelers, 25–40, plan trips independently, mobile-first.",
  channels:["App Store Ads","Instagram Reels Ads","Influencer Travel Vlogs","Push Notifications"],
  budget:[["Instagram Reels Ads",35],["Influencer Travel Vlogs",35],["App Store Ads",20],["Push Notifications",10]],
  metrics:{reach:"2.2M",ctr:"2.9%",engagement:"6.1%",conversions:"48,000 downloads",sales:"1,900 bookings"},
  comments:["Downloaded because the reel made the AI planner look amazing, but it just gave generic itineraries.",
    "Feature shown in the ad ('type a mood, get a trip') doesn't actually exist yet in the app.",
    "Uninstalled within a day, felt misleading."],
  social:[["Instagram",85],["TikTok",64],["YouTube",29]],
  mistake:"Ad creative showcased an aspirational, more advanced version of the AI feature than what was actually shipped in the live app, creating a feature-expectation gap that drove uninstalls immediately after download.",
  clues:[
    "Download volume is very high, but bookings (the real business outcome) are disproportionately tiny relative to downloads.",
    "Comments explicitly describe a specific advertised feature ('type a mood, get a trip') that isn't available in the app.",
    "The influencer vlogs and reels were produced from an early product demo/mockup, not the shipped app version."
  ],
  explanation:"This is a classic 'ad promises a future feature as if it's live today' mistake. Marketing creative was built from a pre-launch product demo, but the actual shipped app was simpler, so users who downloaded because of a specific promised capability were immediately let down — driving fast uninstalls despite an outstanding download funnel.",
  improvements:[
    "Require final QA sign-off on the shipped app before any feature is depicted in ad creative.",
    "If teasing an upcoming feature, clearly label it 'coming soon' rather than showing it as live.",
    "Track Day-1 retention/uninstall rate as a key campaign metric, not just install volume."
  ]
},
{
  company:"BrightPath Online Academy",
  industry:"EdTech / Online Learning",
  objective:"Drive enrollments for a new data-analytics certification course.",
  audience:"Working professionals, 26–40, seeking career upskilling.",
  channels:["LinkedIn Ads","YouTube Pre-roll","Webinars","Email Nurture"],
  budget:[["LinkedIn Ads",40],["YouTube Pre-roll",25],["Webinars",20],["Email Nurture",15]],
  metrics:{reach:"690K",ctr:"2.2%",engagement:"3.1%",conversions:"1,320 enrollments",sales:"₹1.6Cr"},
  comments:["Enrolled expecting live mentor sessions like the ad implied, turned out to be pre-recorded only.",
    "Webinar promised 'guaranteed job placement help' — support team says that's not actually offered.",
    "Requested a refund, felt the course was oversold."],
  social:[["LinkedIn",55],["YouTube",34],["Instagram",12]],
  mistake:"Webinar and ad messaging overstated support features (live mentorship, guaranteed placement help) beyond what the actual course delivers, generating enrollments through overpromising that led to refund requests and trust damage.",
  clues:[
    "Enrollment and revenue numbers look strong at a glance, but refund/complaint signals aren't part of the visible top-line metrics.",
    "Comments specifically cite mismatches between promised support ('live mentors', 'guaranteed placement') and actual delivery.",
    "The webinar script includes placement/mentorship language that isn't in the official course terms."
  ],
  explanation:"Overpromising in webinars and ads can spike short-term enrollments, but when delivery doesn't match the pitch, it results in refunds, negative reviews, and long-term brand damage — a cost that doesn't show up until after the sale is already booked as 'revenue'.",
  improvements:[
    "Align webinar scripts and ad copy strictly with actual course deliverables and terms.",
    "If mentorship/placement support is aspirational or limited, state exact scope and limits clearly upfront.",
    "Track refund rate and NPS as core campaign health metrics, not just enrollment count."
  ]
},
{
  company:"Aurelia Jewelry Atelier",
  industry:"Luxury / Fashion Jewelry",
  objective:"Drive online sales for a new gold-plated jewelry collection targeting a younger, aspirational audience.",
  audience:"Aspirational shoppers, 20–30, drawn to affordable luxury.",
  channels:["Instagram Ads","Pinterest Ads","Affiliate Marketing","Email"],
  budget:[["Instagram Ads",45],["Affiliate Marketing",25],["Pinterest Ads",20],["Email",10]],
  metrics:{reach:"1.4M",ctr:"1.9%",engagement:"4.0%",conversions:"2,600",sales:"₹52L"},
  comments:["Piece tarnished within two weeks, ad called it 'lasting luxury' which feels like false advertising now.",
    "For the price, expected better quality given how it was marketed.",
    "Returned it and won't trust the brand's claims again."],
  social:[["Instagram",76],["Pinterest",41],["Facebook",15]],
  mistake:"Premium, durability-focused language ('lasting luxury') was used to market a gold-plated (not solid gold) product line, setting quality expectations the actual materials couldn't meet, resulting in trust damage once the product tarnished.",
  clues:[
    "Sales and engagement numbers are strong, suggesting the aspirational messaging was persuasive.",
    "Comments specifically reference tarnishing and a mismatch with 'lasting luxury' claims.",
    "Product listings mention 'gold-plated' only in small print within a materials tab, not in ad headlines."
  ],
  explanation:"Language like 'lasting luxury' implies durability standards associated with solid gold, but gold-plated jewelry has known limitations. When marketing borrows premium-tier language for a mid-tier material, the mismatch surfaces quickly through real-world wear — damaging trust exactly when customers expect the product to hold up.",
  improvements:[
    "Replace durability-implying language with accurate positioning like 'affordable elegance' or 'everyday shine'.",
    "Clearly state 'gold-plated' in ad creative and above-the-fold on product pages, not just in fine print.",
    "Include simple care instructions to help manage tarnishing expectations proactively."
  ]
},
{
  company:"Pathforge Career Coaching",
  industry:"Professional Services / Coaching",
  objective:"Generate paid consultation bookings for 1:1 career coaching packages.",
  audience:"Mid-career professionals, 30–45, considering a career pivot.",
  channels:["Facebook Ads","LinkedIn Ads","Podcast Sponsorships","Retargeting"],
  budget:[["Facebook Ads",35],["LinkedIn Ads",30],["Podcast Sponsorships",25],["Retargeting",10]],
  metrics:{reach:"380K",ctr:"1.6%",engagement:"2.3%",conversions:"520 bookings",sales:"210 paid packages"},
  comments:["The free intro call was basically a sales pitch, felt tricked since the ad called it a 'consultation'.",
    "Expected actual coaching advice in the first call, got none, just an upsell.",
    "Didn't book the paid package because the free call felt like a bait-and-switch."],
  social:[["LinkedIn",45],["Facebook",26],["Instagram",10]],
  mistake:"The advertised 'free consultation' was structured entirely as a sales conversation rather than delivering any real value upfront, creating a bait-and-switch perception that suppressed paid conversion despite a healthy booking rate.",
  clues:[
    "Booking volume (520) is decent, but the paid-package conversion rate from those bookings is low (about 40%).",
    "Comments specifically describe the free call as a pitch rather than genuine coaching, contrary to the word 'consultation'.",
    "Internal call scripts (referenced in campaign notes) allocate 90% of the free call time to selling the paid package."
  ],
  explanation:"Calling something a 'consultation' sets an expectation of receiving real guidance, even briefly. When the actual call is almost entirely a sales pitch, prospects feel misled at the exact moment trust needed to be built — leading many qualified bookings to decline the paid offer.",
  improvements:[
    "Restructure the free call to include at least one genuine, actionable piece of advice before any pitch.",
    "Rename the offer to set accurate expectations, e.g., 'strategy preview call' if a pitch is the primary purpose.",
    "Train coaches with a script balancing value delivery and offer presentation, not pure selling."
  ]
},
{
  company:"CircuitCraft Electronics",
  industry:"Consumer Electronics / DIY Kits",
  objective:"Drive sales of a beginner-friendly electronics DIY kit to parents and hobbyists.",
  audience:"Parents of curious kids and adult hobbyist beginners, 30–50.",
  channels:["YouTube Tutorial Ads","Facebook Ads","Amazon Ads","Email"],
  budget:[["YouTube Tutorial Ads",40],["Facebook Ads",30],["Amazon Ads",20],["Email",10]],
  metrics:{reach:"720K",ctr:"1.5%",engagement:"3.0%",conversions:"1,760",sales:"₹31L"},
  comments:["Kit ad showed a slick, easy build, but real instructions were confusing and skipped steps.",
    "My kid gave up halfway, way harder than advertised for 'beginners'.",
    "Watched the ad video multiple times because the actual manual didn't match it at all."],
  social:[["YouTube",68],["Facebook",35],["Instagram",19]],
  mistake:"The tutorial-style ad used a professionally simplified, edited build process that didn't match the complexity of the real included instruction manual, setting false expectations of ease for a 'beginner' audience.",
  clues:[
    "Sales are solid, but customer sentiment signals a growing satisfaction gap not reflected in the sales number alone.",
    "Comments describe a mismatch between the smooth ad demonstration and a confusing real-world manual.",
    "The ad video was produced by an experienced in-house engineer, while the retail manual was written separately by a different team."
  ],
  explanation:"When a highly polished ad demo is created by an expert without involving the team that writes the actual customer-facing instructions, a gap opens between 'how easy this looks' and 'how easy this actually is.' For a beginner-targeted product, that mismatch directly undermines the core promise of accessibility.",
  improvements:[
    "Have the same team validate both the ad demo and retail instruction manual for consistency.",
    "User-test the actual included manual with real beginners before finalizing ad claims of ease.",
    "Add a supplementary video walkthrough matching the real manual, linked via QR code in the box."
  ]
}
];

/* ---------------------- STATE ---------------------- */
const state = {
  screen:"intro", // intro, assignment, board, investigate, solve, closed, report
  caseData:null,
  examined:{}, // key -> bool
  connections:[], // pairs of evidence keys connected by red string
  dragFrom:null,
  selectedOption:null,
  solved:false,
  totalClueTypes:["mistake","clue0","clue1","clue2","comments","metrics","social"]
};

const root = document.getElementById("root");

function pickRandomCase(){
  const idx = Math.floor(Math.random()*CASES.length);
  return {...CASES[idx], __caseNumber: String(1000+idx)};
}

/* ---------------------- UTIL ---------------------- */
function el(tag, attrs={}, children=[]){
  const e = document.createElement(tag);
  for(const k in attrs){
    if(k==="class") e.className = attrs[k];
    else if(k==="html") e.innerHTML = attrs[k];
    else if(k.startsWith("on") && typeof attrs[k]==="function") e.addEventListener(k.slice(2), attrs[k]);
    else e.setAttribute(k, attrs[k]);
  }
  (Array.isArray(children)?children:[children]).forEach(c=>{
    if(c==null) return;
    if(typeof c==="string") e.appendChild(document.createTextNode(c));
    else e.appendChild(c);
  });
  return e;
}
function clear(node){ while(node.firstChild) node.removeChild(node.firstChild); }
function rand(min,max){ return Math.random()*(max-min)+min; }

/* ---------------------- RENDER ROUTER ---------------------- */
function render(){
  clear(root);
  root.appendChild(el("div",{class:"texture-overlay"}));
  const screen = el("div",{class:"screen"});
  switch(state.screen){
    case "intro": screen.appendChild(renderIntro()); break;
    case "assignment": screen.appendChild(renderAssignment()); break;
    case "board": screen.appendChild(renderBoard()); break;
    case "solve": screen.appendChild(renderSolve()); break;
    case "closed": screen.appendChild(renderClosed()); break;
    case "report": screen.appendChild(renderReport()); break;
  }
  root.appendChild(screen);
}

/* ---------------------- HEADER helper ---------------------- */
function brandHeader(caseTagText){
  const brand = el("div",{class:"brand"},[
    el("div",{class:"brand-title"},[
      el("div",{class:"brand-badge"},"🕵️"),
      el("span",{},"Marketing Detective")
    ]),
    caseTagText? el("div",{class:"case-tag"}, caseTagText) : null
  ]);
  return brand;
}

/* ---------------------- SCREEN 1: INTRO ---------------------- */
function renderIntro(){
  const wrap = el("div",{class:"intro-wrap"});
  wrap.appendChild(el("div",{class:"badge-lg"},"🕵️‍♂️"));
  wrap.appendChild(el("h1",{},"Marketing Detective"));
  wrap.appendChild(el("div",{class:"sub"},"Every campaign leaves a trail. Can you find where it went wrong?"));

  const card = el("div",{class:"intro-card"});
  card.appendChild(el("p",{},"You're a marketing investigator called in whenever a campaign's numbers don't add up. A case file lands on your desk — full of metrics, comments, budgets, and social buzz. Somewhere in there is a single mistake driving the whole thing off course."));
  const ol = el("ol",{},[
    el("li",{},[el("b",{},"Get Assigned"),": Receive a randomized confidential case file."]),
    el("li",{},[el("b",{},"Investigate the Board"),": Examine evidence — metrics, comments, budgets, socials."]),
    el("li",{},[el("b",{},"Connect the Clues"),": Drag evidence together to build your theory."]),
    el("li",{},[el("b",{},"Solve the Case"),": Choose the real marketing mistake from your leads."]),
    el("li",{},[el("b",{},"Case Closed"),": Get your verdict and a full learning report."]),
  ]);
  card.appendChild(ol);
  wrap.appendChild(card);

  const btn = el("button",{class:"btn",onclick:()=>{
    state.caseData = pickRandomCase();
    state.examined = {};
    state.connections = [];
    state.selectedOption = null;
    state.solved = false;
    state.screen = "assignment";
    render();
  }},"📁 Get Assigned a Case");
  wrap.appendChild(btn);
  return wrap;
}

/* ---------------------- SCREEN 2: CASE ASSIGNMENT ---------------------- */
function renderAssignment(){
  const wrap = el("div",{});
  wrap.appendChild(brandHeader(null));
  const c = state.caseData;
  const folder = el("div",{class:"folder"});
  folder.appendChild(el("div",{class:"stamp"},"CONFIDENTIAL"));
  folder.appendChild(el("h2",{},"CASE FILE #"+c.__caseNumber));
  folder.appendChild(el("div",{class:"field"},[el("b",{},"Company: "), c.company]));
  folder.appendChild(el("div",{class:"field"},[el("b",{},"Industry: "), c.industry]));
  folder.appendChild(el("div",{class:"field"},[el("b",{},"Objective: "), c.objective]));
  folder.appendChild(el("div",{class:"field"},[el("b",{},"Target Audience: "), c.audience]));
  folder.appendChild(el("div",{class:"field"},[el("b",{},"Status: "), el("span",{class:"redacted"},"████ SOMETHING WENT WRONG ████")]));
  wrap.appendChild(folder);

  const nav = el("div",{class:"nav-row"},[
    el("button",{class:"btn secondary",onclick:()=>{state.screen="intro";render();}},"← Decline Case"),
    el("button",{class:"btn",onclick:()=>{state.screen="board";render();}},"Open Investigation Board →")
  ]);
  nav.style.justifyContent="center";
  nav.style.marginTop="24px";
  nav.style.gap="18px";
  wrap.appendChild(nav);
  return wrap;
}

/* ---------------------- Evidence card definitions ---------------------- */
function getEvidenceDefs(c){
  return [
    {key:"metrics", title:"Campaign Metrics", icon:"📊", sticky:false,
     render:()=>renderMetricsPanel(c)},
    {key:"budget", title:"Budget Allocation", icon:"💰", sticky:false,
     render:()=>renderBudgetPanel(c)},
    {key:"comments", title:"Customer Comments", icon:"💬", sticky:true,
     render:()=>renderCommentsPanel(c)},
    {key:"social", title:"Social Media Performance", icon:"📱", sticky:false,
     render:()=>renderSocialPanel(c)},
    {key:"channels", title:"Marketing Channels", icon:"📡", sticky:true,
     render:()=>renderChannelsPanel(c)},
    {key:"clue0", title:"Field Note #1", icon:"🔍", sticky:false,
     render:()=>renderCluePanel(c.clues[0])},
    {key:"clue1", title:"Field Note #2", icon:"🔍", sticky:false,
     render:()=>renderCluePanel(c.clues[1])},
    {key:"clue2", title:"Field Note #3", icon:"🔍", sticky:false,
     render:()=>renderCluePanel(c.clues[2])}
  ];
}

/* ---------------------- SCREEN 3: BOARD / INVESTIGATION ---------------------- */
function renderBoard(){
  const c = state.caseData;
  const wrap = el("div",{});
  wrap.appendChild(brandHeader("CASE #"+c.__caseNumber));

  const caseHeader = el("div",{class:"case-header"},[
    el("div",{class:"chip"},"🏢 "+c.company),
    el("div",{class:"chip"},"🏷️ "+c.industry),
    el("div",{class:"chip"},"🎯 "+c.objective)
  ]);
  wrap.appendChild(caseHeader);

  const defs = getEvidenceDefs(c);
  const examinedCount = defs.filter(d=>state.examined[d.key]).length;
  const pct = Math.round((examinedCount/defs.length)*100);

  const progWrap = el("div",{class:"progress-wrap"});
  progWrap.appendChild(el("div",{class:"progress-label"},[
    el("span",{},"Investigation Progress"),
    el("span",{},examinedCount+" / "+defs.length+" pieces of evidence examined")
  ]));
  const bar = el("div",{class:"progress-bar"});
  bar.appendChild(el("div",{class:"progress-fill",style:"width:"+pct+"%"}));
  progWrap.appendChild(bar);
  wrap.appendChild(progWrap);

  const board = el("div",{class:"corkboard"});
  const grid = el("div",{class:"board-grid"});

  defs.forEach((d,i)=>{
    const rot = (i%2===0? -1:1) * rand(1.5,5);
    const card = el("div",{
      class:"evidence-card"+(d.sticky?" sticky":"")+(state.examined[d.key]?" examined":""),
      style:"--rot:"+rot+"deg",
      draggable:"true",
      "data-key":d.key,
      onclick:()=>{ openEvidenceModal(d); }
    });
    card.appendChild(el("div",{class:"pin"}));
    card.appendChild(el("h4",{},d.icon+" "+d.title));
    card.appendChild(el("div",{},"Click to examine this piece of evidence."));
    card.appendChild(el("span",{class:"tag"}, state.examined[d.key] ? "Reviewed" : "New"));

    card.addEventListener("dragstart",(ev)=>{
      card.classList.add("dragging");
      state.dragFrom = d.key;
    });
    card.addEventListener("dragend",()=>{ card.classList.remove("dragging"); });
    card.addEventListener("dragover",(ev)=>ev.preventDefault());
    card.addEventListener("drop",(ev)=>{
      ev.preventDefault();
      if(state.dragFrom && state.dragFrom!==d.key){
        const pair = [state.dragFrom, d.key].sort();
        const exists = state.connections.some(p=>p[0]===pair[0]&&p[1]===pair[1]);
        if(!exists){ state.connections.push(pair); }
        state.dragFrom = null;
        render();
      }
    });
    grid.appendChild(card);
  });

  board.appendChild(grid);
  wrap.appendChild(board);

  const hint = el("div",{style:"margin-top:14px;color:var(--text-dim);font-size:.85rem;text-align:center;"},
    "🧵 Tip: drag one card onto another to pin them together with a red string of connection. Examine every piece of evidence to sharpen your theory.");
  wrap.appendChild(hint);

  const nav = el("div",{class:"nav-row"});
  nav.style.justifyContent="center";
  nav.appendChild(el("button",{class:"btn secondary",onclick:()=>{state.screen="assignment";render();}},"← Back to Case File"));
  const solveBtn = el("button",{class:"btn",disabled: examinedCount<defs.length,
    onclick:()=>{state.screen="solve";render();}},
    examinedCount<defs.length? "Examine all evidence to proceed ("+examinedCount+"/"+defs.length+")" : "🧩 Ready to Solve the Case →");
  nav.appendChild(solveBtn);
  wrap.appendChild(nav);

  if(state.connections.length>0){
    const connNote = el("div",{style:"margin-top:12px;text-align:center;color:var(--accent2);font-size:.82rem;"},
      "🧵 "+state.connections.length+" connection(s) pinned on the board.");
    wrap.appendChild(connNote);
  }

  return wrap;
}

/* ---------------------- Evidence detail panels ---------------------- */
function renderMetricsPanel(c){
  const wrap = el("div",{});
  const rows = [
    ["Reach", c.metrics.reach],
    ["CTR", c.metrics.ctr],
    ["Engagement Rate", c.metrics.engagement],
    ["Conversions", c.metrics.conversions],
    ["Sales", c.metrics.sales]
  ];
  rows.forEach(r=>{
    wrap.appendChild(el("div",{class:"metric-row"},[el("span",{},r[0]),el("b",{},r[1])]));
  });
  return wrap;
}
function renderBudgetPanel(c){
  const wrap = el("div",{});
  c.budget.forEach(([label,pct])=>{
    const row = el("div",{class:"bar-row"});
    row.appendChild(el("div",{class:"lbl"},[el("span",{},label),el("span",{},pct+"%")]));
    const track = el("div",{class:"bar-track"});
    const fill = el("div",{class:"bar-fill"});
    track.appendChild(fill);
    row.appendChild(track);
    wrap.appendChild(row);
    setTimeout(()=>{ fill.style.width = pct+"%"; }, 60);
  });
  return wrap;
}
function renderCommentsPanel(c){
  const wrap = el("div",{});
  c.comments.forEach(cm=>{
    wrap.appendChild(el("div",{class:"comment-item"}, cm));
  });
  return wrap;
}
function renderSocialPanel(c){
  const wrap = el("div",{});
  const max = Math.max(...c.social.map(s=>s[1]));
  c.social.forEach(([platform,score])=>{
    const row = el("div",{class:"bar-row"});
    row.appendChild(el("div",{class:"lbl"},[el("span",{},platform),el("span",{},score+" idx")]));
    const track = el("div",{class:"bar-track"});
    const fill = el("div",{class:"bar-fill"});
    track.appendChild(fill);
    row.appendChild(track);
    wrap.appendChild(row);
    setTimeout(()=>{ fill.style.width = Math.round((score/max)*100)+"%"; }, 60);
  });
  return wrap;
}
function renderChannelsPanel(c){
  const wrap = el("div",{});
  const list = el("ul",{style:"padding-left:18px;color:var(--text-dim);line-height:1.7;margin:0;"});
  c.channels.forEach(ch=> list.appendChild(el("li",{},ch)));
  wrap.appendChild(list);
  return wrap;
}
function renderCluePanel(text){
  const wrap = el("div",{});
  wrap.appendChild(el("div",{style:"color:var(--text-dim);line-height:1.6;"}, text));
  return wrap;
}

/* ---------------------- Evidence modal ---------------------- */
function openEvidenceModal(def){
  state.examined[def.key] = true;
  const overlay = el("div",{style:`
    position:fixed;inset:0;background:rgba(0,0,0,.65);z-index:50;
    display:flex;align-items:center;justify-content:center;padding:20px;
    animation:fadeIn .2s ease;`});
  const modal = el("div",{class:"data-panel",style:"max-width:520px;width:100%;position:relative;box-shadow:0 20px 60px rgba(0,0,0,.6);"});
  modal.appendChild(el("h3",{},def.icon+" "+def.title));
  modal.appendChild(def.render());
  const closeBtn = el("button",{class:"btn secondary",style:"margin-top:16px;"},"Close & Pin Back to Board");
  closeBtn.addEventListener("click",()=>{ document.body.removeChild(overlay); render(); });
  modal.appendChild(closeBtn);
  overlay.appendChild(modal);
  overlay.addEventListener("click",(e)=>{ if(e.target===overlay){ document.body.removeChild(overlay); render(); } });
  document.body.appendChild(overlay);
}

/* ---------------------- SCREEN 4: SOLVE ---------------------- */
function buildOptions(c){
  // correct + 3 plausible distractors built from other cases' mistakes
  const distractorPool = CASES.filter(x=>x.company!==c.company).map(x=>x.mistake);
  // shuffle and take 3
  const shuffled = distractorPool.sort(()=>Math.random()-0.5).slice(0,3);
  const options = [c.mistake, ...shuffled].sort(()=>Math.random()-0.5);
  return options;
}

function renderSolve(){
  const c = state.caseData;
  if(!state._options){ state._options = buildOptions(c); }
  const wrap = el("div",{});
  wrap.appendChild(brandHeader("CASE #"+c.__caseNumber));
  wrap.appendChild(el("h2",{},"🧩 Solve the Case"));
  wrap.appendChild(el("p",{style:"color:var(--text-dim);"},"Based on the evidence board, which of the following is the true primary marketing mistake behind "+c.company+"'s underperformance?"));

  const panel = el("div",{class:"solve-panel"});
  const list = el("div",{class:"option-list"});
  state._options.forEach((opt,i)=>{
    const isCorrect = opt===c.mistake;
    const btn = el("button",{class:"option-btn"+(state.selectedOption===i?" selected":""), style:"width:100%;"});
    btn.appendChild(document.createTextNode(opt));
    btn.addEventListener("click",()=>{
      if(state.solved) return;
      state.selectedOption = i;
      render();
    });
    list.appendChild(btn);
  });
  panel.appendChild(list);

  const submit = el("button",{class:"btn",style:"margin-top:20px;",
    disabled: state.selectedOption===null,
    onclick:()=>{
      state.solved = true;
      const chosen = state._options[state.selectedOption];
      state.wasCorrect = chosen === c.mistake;
      state.screen = "closed";
      render();
    }},"🔒 Lock In Verdict");
  panel.appendChild(submit);
  wrap.appendChild(panel);

  const back = el("div",{class:"nav-row"});
  back.style.justifyContent="center";
  back.appendChild(el("button",{class:"btn secondary",onclick:()=>{state.screen="board";render();}},"← Back to Board"));
  wrap.appendChild(back);

  return wrap;
}

/* ---------------------- SCREEN 5: CASE CLOSED ---------------------- */
function renderClosed(){
  const c = state.caseData;
  const wrap = el("div",{class:"closed-wrap"});
  wrap.appendChild(el("div",{class:"stamp-big"}, state.wasCorrect? "CASE CLOSED" : "CASE REOPENED"));
  wrap.appendChild(el("div",{class:"verdict"},
    state.wasCorrect
      ? "🎉 Sharp eyes, detective. You correctly identified the mistake behind "+c.company+"'s campaign."
      : "🤔 Not quite — the real culprit was hiding in the clues. Let's review what actually happened."
  ));
  const btn = el("button",{class:"btn",style:"margin-top:30px;",onclick:()=>{state.screen="report";render();}},"📋 View Learning Report →");
  wrap.appendChild(btn);

  // confetti only if correct
  if(state.wasCorrect){
    for(let i=0;i<40;i++){
      const dot = el("div",{class:"confetti-dot"});
      const size = rand(5,10);
      dot.style.width = size+"px";
      dot.style.height = size+"px";
      dot.style.left = rand(0,100)+"vw";
      dot.style.top = "-20px";
      dot.style.background = ["#d97757","#eb9370","#e0a458","#f0e6da"][Math.floor(rand(0,4))];
      dot.style.animationDuration = rand(2.2,4)+"s";
      dot.style.position="fixed";
      dot.style.zIndex="60";
      document.body.appendChild(dot);
      setTimeout(()=>{ if(dot.parentNode) dot.parentNode.removeChild(dot); }, 4200);
    }
  }
  return wrap;
}

/* ---------------------- SCREEN 6: LEARNING REPORT ---------------------- */
function renderReport(){
  const c = state.caseData;
  const wrap = el("div",{});
  wrap.appendChild(brandHeader("CASE #"+c.__caseNumber+" — CLOSED"));
  wrap.appendChild(el("h2",{},"📋 Learning Report: "+c.company));

  const verdictCard = el("div",{class:"report-card"});
  verdictCard.appendChild(el("h3",{}, state.wasCorrect? "✅ Correct Diagnosis" : "❌ Missed Diagnosis"));
  verdictCard.appendChild(el("p",{style:"color:var(--text-dim);line-height:1.6;"}, "Primary Marketing Mistake: "+c.mistake));
  wrap.appendChild(verdictCard);

  const explainCard = el("div",{class:"report-card"});
  explainCard.appendChild(el("h3",{},"🧠 Why This Happened"));
  explainCard.appendChild(el("p",{style:"color:var(--text-dim);line-height:1.6;"}, c.explanation));
  wrap.appendChild(explainCard);

  const cluesCard = el("div",{class:"report-card"});
  cluesCard.appendChild(el("h3",{},"🔍 Supporting Clues You Uncovered"));
  const ul = el("ul",{});
  c.clues.forEach(cl=> ul.appendChild(el("li",{},cl)));
  cluesCard.appendChild(ul);
  wrap.appendChild(cluesCard);

  const impCard = el("div",{class:"report-card"});
  impCard.appendChild(el("h3",{},"🛠️ Suggested Improvements"));
  const ul2 = el("ul",{});
  c.improvements.forEach(im=> ul2.appendChild(el("li",{},im)));
  impCard.appendChild(ul2);
  wrap.appendChild(impCard);

  // simple animated bar chart summarizing funnel (reach->ctr->engagement->conversion is qualitative, so just show budget vs sales conceptually)
  const chartCard = el("div",{class:"report-card"});
  chartCard.appendChild(el("h3",{},"📈 Case Metric Snapshot"));
  const svgWrap = el("div",{class:"chart-wrap"});
  svgWrap.appendChild(buildMiniChart(c));
  chartCard.appendChild(svgWrap);
  wrap.appendChild(chartCard);

  const nav = el("div",{class:"nav-row"});
  nav.style.justifyContent="center";
  nav.appendChild(el("button",{class:"btn secondary",onclick:()=>{state.screen="board";render();}},"← Revisit Board"));
  nav.appendChild(el("button",{class:"btn",onclick:()=>{
    state.caseData = pickRandomCase();
    state.examined = {};
    state.connections = [];
    state.selectedOption = null;
    state.solved = false;
    state._options = null;
    state.screen = "assignment";
    render();
  }},"🎲 Get a New Case"));
  wrap.appendChild(nav);

  return wrap;
}

function buildMiniChart(c){
  const values = c.social.map(s=>s[1]);
  const max = Math.max(...values);
  const width = 560, height = 180, barW = width/values.length - 16;
  const svg = document.createElementNS("http://www.w3.org/2000/svg","svg");
  svg.setAttribute("viewBox","0 0 "+width+" "+(height+30));
  svg.setAttribute("width","100%");
  svg.setAttribute("height","210");
  c.social.forEach(([label,val],i)=>{
    const h = (val/max)*(height-30);
    const x = i*(barW+16)+10;
    const y = height-h;
    const rect = document.createElementNS("http://www.w3.org/2000/svg","rect");
    rect.setAttribute("x",x); rect.setAttribute("y",height);
    rect.setAttribute("width",barW); rect.setAttribute("height",0);
    rect.setAttribute("rx","4");
    rect.setAttribute("fill","url(#grad1)");
    svg.appendChild(rect);
    // animate
    setTimeout(()=>{
      rect.setAttribute("y", y);
      rect.setAttribute("height", h);
      rect.style.transition="y 1s ease, height 1s ease";
    }, 80);
    const text = document.createElementNS("http://www.w3.org/2000/svg","text");
    text.setAttribute("x", x+barW/2);
    text.setAttribute("y", height+18);
    text.setAttribute("text-anchor","middle");
    text.setAttribute("fill","#c9baa6");
    text.setAttribute("font-size","11");
    text.textContent = label;
    svg.appendChild(text);

    const valText = document.createElementNS("http://www.w3.org/2000/svg","text");
    valText.setAttribute("x", x+barW/2);
    valText.setAttribute("y", y-6);
    valText.setAttribute("text-anchor","middle");
    valText.setAttribute("fill","#eb9370");
    valText.setAttribute("font-size","11");
    valText.textContent = val;
    svg.appendChild(valText);
  });
  const defs = document.createElementNS("http://www.w3.org/2000/svg","defs");
  const grad = document.createElementNS("http://www.w3.org/2000/svg","linearGradient");
  grad.setAttribute("id","grad1"); grad.setAttribute("x1","0"); grad.setAttribute("y1","0"); grad.setAttribute("x2","0"); grad.setAttribute("y2","1");
  const s1 = document.createElementNS("http://www.w3.org/2000/svg","stop");
  s1.setAttribute("offset","0%"); s1.setAttribute("stop-color","#eb9370");
  const s2 = document.createElementNS("http://www.w3.org/2000/svg","stop");
  s2.setAttribute("offset","100%"); s2.setAttribute("stop-color","#d97757");
  grad.appendChild(s1); grad.appendChild(s2);
  defs.appendChild(grad);
  svg.insertBefore(defs, svg.firstChild);
  return svg;
}

/* ---------------------- INIT ---------------------- */
render();
</script>
</body>
</html>
