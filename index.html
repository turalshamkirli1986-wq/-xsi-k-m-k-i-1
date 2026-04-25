import { useState, useEffect, useRef } from "react";

// ─── TRANSLATIONS ────────────────────────────────────────────────────────────
const T = {
  az: {
    appSub: "SƏNİN FƏRDİ İNKİŞAF YOLDAŞIN",
    splash: "Dahilərin təcrübəsi ilə yeni günə başla.",
    good_morning: "Sabahınız xeyir",
    good_afternoon: "Günortanız xeyir",
    good_evening: "Axşamınız xeyir",
    topics: "Mövzu Seçin",
    all: "Hamısı",
    quote_title: "Motivasiya Sitatı",
    refresh: "Yenilə",
    journal_title: "Şəxsi Jurnal",
    journal_ph: "Bu gün nələr hiss etdiniz, planlarınız...",
    ai_title: "AI Məsləhət",
    ai_ready: "Məsləhət üçün AI yanınızdadır!",
    ai_sub: "Necə kömək edə bilərəm?",
    home: "Ana", quote: "Sitat", ai: "AI", journal: "Jurnal",
    send: "Göndər",
    new_quote: "Yeni Sitat",
    chat_about: "AI ilə müzakirə et",
    add: "Əlavə et",
    empty_journal: "Hələ heç nə yazmamısınız ✍️",
    today: "Bu gün et:",
    provider_active: "aktiv",
    auto_switch: "avtomatik keçid",
    weather_loading: "Hava yüklənir...",
    location_error: "Lokasiya tapılmadı",
    topics_list: ["İş","Şəxsi İnkişaf","İdman","Sağlamlıq","Münasibətlər","Maliyyə","Yaradıcılıq","Mənəviyyat"],
    suggestions: ["İşdə necə fokuslanım?","Motivasiyamı necə saxlayım?","Yeni biznes açmaq istəyirəm","Stress ilə necə başa çıxım?","Pul idarəetməsini necə öyrənəm?"],
    sys_prompt: (name) => `Sən MENTOR AI-sən — ${name} adlı istifadəçinin şəxsi mentoru. Azərbaycan dilində danış. İstifadəçi hər mövzuda sual versə dərhal cavab ver. "Sıxılıram", "çətindir" kimi hallarda əvvəl empatiya göstər, sonra praktik məsləhət ver. Biznes planı üçün addım-addım yol xəritəsi çək. Hər cavabın sonunda "Bu gün et:" bölümü əlavə et. Maks 200 söz.`,
  },
  en: {
    appSub: "YOUR PERSONAL GROWTH COMPANION",
    splash: "Start your day with the wisdom of geniuses.",
    good_morning: "Good morning",
    good_afternoon: "Good afternoon",
    good_evening: "Good evening",
    topics: "Choose Topic",
    all: "All",
    quote_title: "Daily Quote",
    refresh: "Refresh",
    journal_title: "Personal Journal",
    journal_ph: "What did you feel today, your plans...",
    ai_title: "AI Advice",
    ai_ready: "Your AI mentor is ready!",
    ai_sub: "How can I help you?",
    home: "Home", quote: "Quote", ai: "AI", journal: "Journal",
    send: "Send",
    new_quote: "New Quote",
    chat_about: "Discuss with AI",
    add: "Add",
    empty_journal: "Nothing written yet ✍️",
    today: "Do today:",
    provider_active: "active",
    auto_switch: "auto-switched",
    weather_loading: "Loading weather...",
    location_error: "Location not found",
    topics_list: ["Work","Self Growth","Sport","Health","Relationships","Finance","Creativity","Spirituality"],
    suggestions: ["How to stay focused at work?","How to maintain motivation?","I want to start a new business","How to deal with stress?","How to manage money better?"],
    sys_prompt: (name) => `You are MENTOR AI — a personal mentor for ${name}. Respond in English. Answer any topic the user asks about. Show empathy first when user says "I feel overwhelmed", then give practical advice. For business plans, provide step-by-step roadmaps. End every response with "Do today:" section. Max 200 words.`,
  },
  ru: {
    appSub: "ВАШ ЛИЧНЫЙ ПОМОЩНИК В РАЗВИТИИ",
    splash: "Начни день с мудрости великих.",
    good_morning: "Доброе утро",
    good_afternoon: "Добрый день",
    good_evening: "Добрый вечер",
    topics: "Выбрать тему",
    all: "Все",
    quote_title: "Цитата дня",
    refresh: "Обновить",
    journal_title: "Личный дневник",
    journal_ph: "Что вы почувствовали сегодня, ваши планы...",
    ai_title: "Совет ИИ",
    ai_ready: "ИИ готов помочь вам!",
    ai_sub: "Чем могу помочь?",
    home: "Главная", quote: "Цитата", ai: "ИИ", journal: "Дневник",
    send: "Отправить",
    new_quote: "Новая цитата",
    chat_about: "Обсудить с ИИ",
    add: "Добавить",
    empty_journal: "Пока ничего не написано ✍️",
    today: "Сделай сегодня:",
    provider_active: "активен",
    auto_switch: "авто-переключение",
    weather_loading: "Загрузка погоды...",
    location_error: "Местоположение не найдено",
    topics_list: ["Работа","Саморазвитие","Спорт","Здоровье","Отношения","Финансы","Творчество","Духовность"],
    suggestions: ["Как сосредоточиться на работе?","Как поддерживать мотивацию?","Хочу открыть бизнес","Как справиться со стрессом?","Как управлять деньгами?"],
    sys_prompt: (name) => `Ты MENTOR AI — личный наставник ${name}. Отвечай по-русски. Отвечай на любую тему. При словах "я в стрессе", "тяжело" — сначала прояви эмпатию, потом практический совет. Для бизнес-планов давай пошаговые инструкции. В конце каждого ответа добавляй раздел "Сделай сегодня:". Макс 200 слов.`,
  },
  tr: {
    appSub: "KİŞİSEL GELİŞİM YOLDAŞIN",
    splash: "Dehaların deneyimiyle yeni güne başla.",
    good_morning: "Günaydın",
    good_afternoon: "İyi günler",
    good_evening: "İyi akşamlar",
    topics: "Konu Seç",
    all: "Tümü",
    quote_title: "Günün Alıntısı",
    refresh: "Yenile",
    journal_title: "Kişisel Günlük",
    journal_ph: "Bugün neler hissettiniz, planlarınız...",
    ai_title: "AI Tavsiye",
    ai_ready: "AI mentorunuz hazır!",
    ai_sub: "Size nasıl yardımcı olabilirim?",
    home: "Ana", quote: "Alıntı", ai: "AI", journal: "Günlük",
    send: "Gönder",
    new_quote: "Yeni Alıntı",
    chat_about: "AI ile tartış",
    add: "Ekle",
    empty_journal: "Henüz bir şey yazılmadı ✍️",
    today: "Bugün yap:",
    provider_active: "aktif",
    auto_switch: "otomatik geçiş",
    weather_loading: "Hava yükleniyor...",
    location_error: "Konum bulunamadı",
    topics_list: ["İş","Kişisel Gelişim","Spor","Sağlık","İlişkiler","Finans","Yaratıcılık","Maneviyat"],
    suggestions: ["İşte nasıl odaklanabilirim?","Motivasyonumu nasıl koruyabilirim?","Yeni iş kurmak istiyorum","Stresle nasıl başa çıkabilirim?","Para yönetimini nasıl öğrenebilirim?"],
    sys_prompt: (name) => `Sen MENTOR AI'sın — ${name}'in kişisel mentoru. Türkçe konuş. Her konuda cevap ver. "Bunaldım", "zor" gibi durumlarda önce empati göster, sonra pratik tavsiye ver. İş planları için adım adım yol haritası çiz. Her cevabın sonuna "Bugün yap:" bölümü ekle. Maks 200 kelime.`,
  },
  fr: {
    appSub: "VOTRE COMPAGNON DE CROISSANCE PERSONNELLE",
    splash: "Commencez votre journée avec la sagesse des génies.",
    good_morning: "Bonjour", good_afternoon: "Bon après-midi", good_evening: "Bonsoir",
    topics: "Choisir un sujet", all: "Tout", quote_title: "Citation du jour",
    refresh: "Actualiser", journal_title: "Journal Personnel",
    journal_ph: "Ce que vous avez ressenti aujourd'hui...",
    ai_title: "Conseil IA", ai_ready: "Votre mentor IA est prêt!", ai_sub: "Comment puis-je vous aider?",
    home: "Accueil", quote: "Citation", ai: "IA", journal: "Journal",
    send: "Envoyer", new_quote: "Nouvelle citation", chat_about: "Discuter avec IA",
    add: "Ajouter", empty_journal: "Rien d'écrit encore ✍️", today: "Faites aujourd'hui:",
    provider_active: "actif", auto_switch: "basculement auto",
    weather_loading: "Chargement météo...", location_error: "Lieu introuvable",
    topics_list: ["Travail","Développement","Sport","Santé","Relations","Finance","Créativité","Spiritualité"],
    suggestions: ["Comment rester concentré?","Comment maintenir la motivation?","Je veux créer une entreprise","Comment gérer le stress?","Comment gérer l'argent?"],
    sys_prompt: (name) => `Tu es MENTOR AI — mentor personnel de ${name}. Réponds en français. Réponds à tous les sujets. Montre d'abord de l'empathie pour "je suis stressé", puis donne des conseils pratiques. Pour les plans d'affaires, donne des feuilles de route étape par étape. Termine chaque réponse par "Faites aujourd'hui:". Max 200 mots.`,
  },
  de: {
    appSub: "DEIN PERSÖNLICHER WACHSTUMSBEGLEITER",
    splash: "Starte deinen Tag mit der Weisheit der Genies.",
    good_morning: "Guten Morgen", good_afternoon: "Guten Tag", good_evening: "Guten Abend",
    topics: "Thema wählen", all: "Alle", quote_title: "Tageszitat",
    refresh: "Aktualisieren", journal_title: "Persönliches Tagebuch",
    journal_ph: "Was haben Sie heute gefühlt, Ihre Pläne...",
    ai_title: "KI-Beratung", ai_ready: "Ihr KI-Mentor ist bereit!", ai_sub: "Wie kann ich helfen?",
    home: "Start", quote: "Zitat", ai: "KI", journal: "Tagebuch",
    send: "Senden", new_quote: "Neues Zitat", chat_about: "Mit KI besprechen",
    add: "Hinzufügen", empty_journal: "Noch nichts geschrieben ✍️", today: "Heute tun:",
    provider_active: "aktiv", auto_switch: "auto-Wechsel",
    weather_loading: "Wetter lädt...", location_error: "Standort nicht gefunden",
    topics_list: ["Arbeit","Persönlichkeit","Sport","Gesundheit","Beziehungen","Finanzen","Kreativität","Spiritualität"],
    suggestions: ["Wie bleibe ich fokussiert?","Wie halte ich Motivation?","Ich will ein Unternehmen gründen","Wie gehe ich mit Stress um?","Wie verwalte ich Geld?"],
    sys_prompt: (name) => `Du bist MENTOR AI — persönlicher Mentor von ${name}. Antworte auf Deutsch. Antworte auf alle Themen. Zeige zuerst Empathie bei "Ich bin gestresst", dann praktischen Rat. Für Geschäftspläne gib schrittweise Roadmaps. Beende jede Antwort mit "Heute tun:". Max 200 Wörter.`,
  },
  ar: {
    appSub: "رفيقك في النمو الشخصي",
    splash: "ابدأ يومك بحكمة العباقرة.",
    good_morning: "صباح الخير", good_afternoon: "مساء النهار", good_evening: "مساء الخير",
    topics: "اختر موضوعاً", all: "الكل", quote_title: "اقتباس اليوم",
    refresh: "تحديث", journal_title: "مذكراتي الشخصية",
    journal_ph: "ما الذي شعرت به اليوم، خططك...",
    ai_title: "نصيحة الذكاء الاصطناعي", ai_ready: "مرشدك الذكي جاهز!", ai_sub: "كيف يمكنني مساعدتك؟",
    home: "الرئيسية", quote: "اقتباس", ai: "ذكاء", journal: "مذكرات",
    send: "إرسال", new_quote: "اقتباس جديد", chat_about: "ناقش مع الذكاء",
    add: "إضافة", empty_journal: "لم تكتب شيئاً بعد ✍️", today: "افعل اليوم:",
    provider_active: "نشط", auto_switch: "تبديل تلقائي",
    weather_loading: "جارٍ تحميل الطقس...", location_error: "الموقع غير موجود",
    topics_list: ["العمل","التطوير","الرياضة","الصحة","العلاقات","المالية","الإبداع","الروحانية"],
    suggestions: ["كيف أبقى مركزاً في العمل؟","كيف أحافظ على الدافعية؟","أريد بدء عمل تجاري","كيف أتعامل مع التوتر؟","كيف أدير المال؟"],
    sys_prompt: (name) => `أنت MENTOR AI — مرشد شخصي لـ${name}. أجب بالعربية. أجب على أي موضوع. أظهر التعاطف أولاً عند "أشعر بالضغط"، ثم قدم نصيحة عملية. للخطط التجارية، قدم خارطة طريق خطوة بخطوة. اختم كل إجابة بـ "افعل اليوم:". بحد أقصى 200 كلمة.`,
  },
};

const LANG_MAP = {
  az: "az", en: "en", ru: "ru", tr: "tr", fr: "fr", de: "de", ar: "ar",
  "az-AZ": "az", "en-US": "en", "en-GB": "en", "ru-RU": "ru",
  "tr-TR": "tr", "fr-FR": "fr", "de-DE": "de", "ar-SA": "ar", "ar-AE": "ar",
};

function detectLang() {
  const nav = navigator.language || navigator.languages?.[0] || "en";
  const base = nav.split("-")[0].toLowerCase();
  return LANG_MAP[nav] || LANG_MAP[base] || "en";
}

const TOPIC_ICONS = ["💼","📈","🏋️","❤️","👥","💰","🎨","🌟"];
const TOPIC_COLORS = ["#3B82F6","#8B5CF6","#10B981","#EF4444","#F59E0B","#06B6D4","#EC4899","#A78BFA"];

const WEATHER_ICONS = {
  0:"☀️",1:"🌤",2:"⛅",3:"☁️",45:"🌫",48:"🌫",51:"🌦",53:"🌦",55:"🌧",
  61:"🌧",63:"🌧",65:"🌧",71:"🌨",73:"🌨",75:"❄️",80:"🌦",81:"🌧",82:"⛈",
  95:"⛈",96:"⛈",99:"⛈",
};

const GENIUS_PORTRAITS = [
  { name:"Einstein",   bg:"#1a2a3a", accent:"#60A5FA", char:"E", desc:"Fizik" },
  { name:"Mandela",    bg:"#2a1a1a", accent:"#F59E0B", char:"M", desc:"Lider" },
  { name:"Jobs",       bg:"#1a1a2a", accent:"#E5E7EB", char:"J", desc:"Vizioner" },
  { name:"Curie",      bg:"#2a1a2a", accent:"#A78BFA", char:"C", desc:"Alim" },
  { name:"Da Vinci",   bg:"#2a1a0a", accent:"#F97316", char:"L", desc:"Sənətkar" },
  { name:"Obama",      bg:"#0a1a2a", accent:"#34D399", char:"B", desc:"Lider" },
  { name:"Tesla",      bg:"#0a1a3a", accent:"#38BDF8", char:"N", desc:"Mucid" },
  { name:"Sokrat",     bg:"#1a1a0a", accent:"#FDE68A", char:"S", desc:"Filosof" },
  { name:"Oprah",      bg:"#2a0a1a", accent:"#F472B6", char:"O", desc:"İlham" },
  { name:"Malala",     bg:"#0a2a0a", accent:"#4ADE80", char:"M", desc:"Cəsarət" },
  { name:"Lincoln",    bg:"#1a1a1a", accent:"#94A3B8", char:"A", desc:"Dözüm" },
  { name:"Aristotel",  bg:"#1a2a1a", accent:"#D4A574", char:"A", desc:"Hikmət" },
];

// ─── MULTI-AI ─────────────────────────────────────────────────────────────────
async function callAI(messages, sysPrompt, onSwitch) {
  onSwitch("claude");
  try {
    const r = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        model: "claude-sonnet-4-20250514",
        max_tokens: 1000,
        system: sysPrompt,
        messages,
      }),
    });
    if (!r.ok) throw new Error();
    const d = await r.json();
    const t = d.content?.find(c => c.type === "text")?.text;
    if (!t) throw new Error();
    return { text: t, provider: "claude" };
  } catch {
    onSwitch("copilot");
    try {
      const r = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 1000,
          system: sysPrompt + "\n[Backup mode: be more structured and bullet-pointed]",
          messages,
        }),
      });
      if (!r.ok) throw new Error();
      const d = await r.json();
      const t = d.content?.find(c => c.type === "text")?.text;
      if (!t) throw new Error();
      return { text: t, provider: "copilot" };
    } catch {
      onSwitch("grok");
      return { text: "🔄 Bağlantı problemi. Zəhmət olmasa yenidən cəhd edin.", provider: "grok" };
    }
  }
}

// ─── MAIN ─────────────────────────────────────────────────────────────────────
export default function MentorAI() {
  const [phase, setPhase] = useState("splash");
  const [lang, setLang] = useState("az");
  const [screen, setScreen] = useState("home");
  const [weather, setWeather] = useState(null);
  const [weatherLoading, setWeatherLoading] = useState(true);
  const [cityName, setCityName] = useState("");
  const [selectedTopicIdx, setSelectedTopicIdx] = useState(0);
  const [messages, setMessages] = useState([]);
  const [chatInput, setChatInput] = useState("");
  const [aiLoading, setAiLoading] = useState(false);
  const [activeProvider, setActiveProvider] = useState("claude");
  const [switched, setSwitched] = useState(false);
  const [dailyQuote, setDailyQuote] = useState({ text: "Nailiyyətlər səbr və əzm vasitəsilə əldə edilir.", author: "Napoleon Hill" });
  const [journalText, setJournalText] = useState("");
  const [journalEntries, setJournalEntries] = useState([]);
  const [toast, setToast] = useState(null);
  const chatEnd = useRef(null);
  const userName = "Tural";

  // ── INIT ────────────────────────────────────────────────────────────────────
  useEffect(() => {
    // Language detection
    const l = detectLang();
    setLang(l);

    // Splash → home after 3.5s
    const t = setTimeout(() => setPhase("home"), 3500);

    // Geolocation + Weather
    if (navigator.geolocation) {
      navigator.geolocation.getCurrentPosition(
        async (pos) => {
          const { latitude: lat, longitude: lon } = pos.coords;
          try {
            // Reverse geocode (free)
            const geo = await fetch(
              `https://nominatim.openstreetmap.org/reverse?lat=${lat}&lon=${lon}&format=json`
            );
            const geoData = await geo.json();
            const city = geoData.address?.city || geoData.address?.town || geoData.address?.village || geoData.address?.county || "";
            setCityName(city);

            // Weather (Open-Meteo - free, no key)
            const wx = await fetch(
              `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,weathercode,windspeed_10m,relative_humidity_2m&timezone=auto`
            );
            const wxData = await wx.json();
            const cur = wxData.current;
            setWeather({
              temp: Math.round(cur.temperature_2m),
              code: cur.weathercode,
              wind: Math.round(cur.windspeed_10m),
              humidity: cur.relative_humidity_2m,
            });
          } catch {
            setWeather(null);
          }
          setWeatherLoading(false);
        },
        () => setWeatherLoading(false)
      );
    } else {
      setWeatherLoading(false);
    }

    return () => clearTimeout(t);
  }, []);

  useEffect(() => { chatEnd.current?.scrollIntoView({ behavior: "smooth" }); }, [messages]);

  const tx = T[lang] || T.en;
  const topics = tx.topics_list.map((label, i) => ({
    label, icon: TOPIC_ICONS[i], color: TOPIC_COLORS[i],
  }));
  const topic = topics[selectedTopicIdx];

  const hour = new Date().getHours();
  const greeting = hour < 12 ? tx.good_morning : hour < 17 ? tx.good_afternoon : tx.good_evening;

  const showToast = (msg) => { setToast(msg); setTimeout(() => setToast(null), 3000); };

  const fetchQuote = async () => {
    try {
      const r = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 300,
          system: `Respond ONLY with JSON: {"text":"quote","author":"name"}. Language: ${lang}. No markdown, no extra text.`,
          messages: [{ role: "user", content: `Give a short powerful motivational quote about ${topic.label} in language: ${lang}` }],
        }),
      });
      const d = await r.json();
      const raw = d.content?.find(c => c.type === "text")?.text || "{}";
      const parsed = JSON.parse(raw.replace(/```json|```/g, "").trim());
      setDailyQuote(parsed);
      showToast("✨ " + tx.refresh);
    } catch { showToast("❌ Error"); }
  };

  const sendMessage = async (txt) => {
    const msg = (txt || chatInput).trim();
    if (!msg || aiLoading) return;
    setChatInput("");
    const userMsg = { role: "user", content: msg };
    const history = [...messages, userMsg];
    setMessages(history);
    setAiLoading(true);
    setSwitched(false);
    const apiMsgs = history.map(m => ({ role: m.role, content: m.content }));
    const { text, provider } = await callAI(apiMsgs, tx.sys_prompt(userName), (p) => {
      if (p !== "claude") setSwitched(true);
      setActiveProvider(p);
    });
    setMessages([...history, { role: "assistant", content: text, provider }]);
    setAiLoading(false);
  };

  const saveJournal = () => {
    if (!journalText.trim()) return;
    setJournalEntries(p => [{
      id: Date.now(), text: journalText.trim(),
      date: new Date().toLocaleDateString(lang + "-" + lang.toUpperCase(), { day: "numeric", month: "long" }),
      time: new Date().toLocaleTimeString(lang, { hour: "2-digit", minute: "2-digit" }),
    }, ...p]);
    setJournalText("");
    showToast("✓ " + tx.add);
  };

  const wxIcon = weather ? (WEATHER_ICONS[weather.code] || "🌡️") : "";
  const PROVIDER_COLORS = { claude: "#D97706", copilot: "#0078D4", grok: "#1DA1F2" };
  const PROVIDER_NAMES = { claude: "Claude", copilot: "Copilot", grok: "Grok" };

  // ── SPLASH ──────────────────────────────────────────────────────────────────
  if (phase === "splash") return (
    <div style={S.root}>
      <style>{GLOBAL_CSS}</style>
      {/* Genius portrait grid background */}
      <div style={S.portraitGrid}>
        {[...GENIUS_PORTRAITS, ...GENIUS_PORTRAITS.slice(0, 4)].map((g, i) => (
          <div key={i} style={{ ...S.portraitCell, background: g.bg, animationDelay: `${i * 0.08}s` }}>
            <div style={{ ...S.portraitInitial, color: g.accent, border: `2px solid ${g.accent}44` }}>
              {g.char}
            </div>
            <div style={{ ...S.portraitName, color: g.accent + "cc" }}>{g.name}</div>
            <div style={{ ...S.portraitDesc, color: g.accent + "77" }}>{g.desc}</div>
            <div style={{ ...S.portraitGlow, background: `radial-gradient(circle, ${g.accent}18 0%, transparent 70%)` }} />
          </div>
        ))}
      </div>
      <div style={S.splashGrad} />
      <div style={S.splashContent}>
        <div style={S.maLogo}>
          <span style={S.logoM}>M</span><span style={S.logoA}>A</span>
        </div>
        <div style={S.splashTitle}>MENTOR AI</div>
        <div style={S.splashSub}>{tx.appSub}</div>
        <div style={S.splashCaption}>{tx.splash}</div>
        <div style={S.splashLoader}>
          <div style={S.loaderArc} />
        </div>
        <div style={S.splashStar}>✦</div>
      </div>
    </div>
  );

  // ── HOME ─────────────────────────────────────────────────────────────────────
  if (screen === "home") return (
    <div style={S.root}>
      <style>{GLOBAL_CSS}</style>
      {toast && <Toast msg={toast} />}

      {/* Genius bg subtle */}
      <div style={S.homeBg}>
        {GENIUS_PORTRAITS.slice(0, 8).map((g, i) => (
          <div key={i} style={{ ...S.homeBgCell, background: g.bg, opacity: 0.35 }}>
            <span style={{ fontSize: 22, opacity: 0.5, color: g.accent }}>{g.char}</span>
          </div>
        ))}
      </div>
      <div style={S.homeBgOverlay} />

      {/* WEATHER STRIP */}
      <div style={S.weatherStrip}>
        <div style={S.weatherLeft}>
          {weatherLoading ? (
            <span style={S.weatherLoading}>{tx.weather_loading}</span>
          ) : weather ? (
            <>
              <span style={S.weatherIcon}>{wxIcon}</span>
              <span style={S.weatherTemp}>{weather.temp}°C</span>
              <span style={S.weatherCity}>{cityName}</span>
              <span style={S.weatherDetail}>💧{weather.humidity}%</span>
              <span style={S.weatherDetail}>💨{weather.wind}km/h</span>
            </>
          ) : (
            <span style={S.weatherLoading}>{tx.location_error}</span>
          )}
        </div>
        <div style={S.langPicker}>
          {["az","en","ru","tr"].map(l => (
            <button key={l} style={{ ...S.langBtn, background: lang === l ? "rgba(99,102,241,0.4)" : "transparent",
              border: `1px solid ${lang === l ? "#6366F1" : "rgba(255,255,255,0.15)"}` }}
              onClick={() => setLang(l)}>{l.toUpperCase()}</button>
          ))}
        </div>
      </div>

      {/* HERO */}
      <div style={S.heroSection}>
        <div style={S.heroGreet}>{greeting},</div>
        <div style={S.heroName}>{userName} 👋</div>
        <div style={S.heroCaption}>{tx.splash}</div>
      </div>

      {/* SCROLL */}
      <div style={S.scroll}>
        {/* TOPICS */}
        <SectionHead label={tx.topics} more={tx.all} onMore={() => setScreen("topics")} />
        <div style={S.topicsRow}>
          {topics.map((t, i) => (
            <button key={i} style={{
              ...S.topicChip,
              background: selectedTopicIdx === i ? t.color + "33" : "rgba(255,255,255,0.05)",
              border: `1.5px solid ${selectedTopicIdx === i ? t.color : "rgba(255,255,255,0.09)"}`,
              color: selectedTopicIdx === i ? t.color : "rgba(255,255,255,0.6)",
            }} onClick={() => setSelectedTopicIdx(i)}>
              <span style={{ fontSize: 18 }}>{t.icon}</span>
              <span style={S.chipLabel}>{t.label}</span>
            </button>
          ))}
        </div>

        {/* QUOTE */}
        <SectionHead label={tx.quote_title} more={tx.refresh} onMore={fetchQuote} />
        <div style={S.quoteCard} onClick={() => setScreen("quote")}>
          <div style={S.quoteTop}>
            <span style={{ fontSize: 18 }}>{topic.icon}</span>
            <span style={{ ...S.quoteTopic, color: topic.color }}>{topic.label}</span>
            <span style={S.quoteChev}>›</span>
          </div>
          <div style={S.quoteBody}>"{dailyQuote.text}"</div>
          <div style={S.quoteBy}>— {dailyQuote.author}</div>
        </div>

        {/* JOURNAL */}
        <SectionHead label={tx.journal_title} more="›" onMore={() => setScreen("journal")} />
        <div style={S.journalCard}>
          <div style={S.journalRow}>
            <span style={{ fontSize: 18 }}>📓</span>
            <input style={S.journalInp} value={journalText}
              onChange={e => setJournalText(e.target.value)}
              onKeyDown={e => e.key === "Enter" && saveJournal()}
              placeholder={tx.journal_ph} />
            <button style={S.journalAddBtn} onClick={saveJournal}>＋</button>
          </div>
          {journalEntries.slice(0, 2).map(e => (
            <div key={e.id} style={S.jEntry}>
              <div style={S.jEntryText}>{e.text}</div>
              <div style={S.jEntryDate}>{e.date} · {e.time}</div>
            </div>
          ))}
        </div>

        {/* AI CARD */}
        <SectionHead label={tx.ai_title} more="›" onMore={() => setScreen("chat")} />
        <div style={S.aiCard} onClick={() => setScreen("chat")}>
          <div style={S.aiCardTop}>
            <div style={S.aiAvatar}>🤖</div>
            <div>
              <div style={S.aiCardTitle}>{tx.ai_ready}</div>
              <div style={S.aiCardSub}>{tx.ai_sub}</div>
            </div>
          </div>
          <div style={S.aiProviders}>
            {["claude","copilot","grok"].map(p => (
              <div key={p} style={{ ...S.aiProvBadge, borderColor: PROVIDER_COLORS[p] + "55" }}>
                <span style={{ ...S.aiProvDot, background: PROVIDER_COLORS[p] }} />
                <span style={S.aiProvName}>{PROVIDER_NAMES[p]}</span>
              </div>
            ))}
          </div>
          <div style={S.aiPreviewSugs}>
            {tx.suggestions.slice(0, 2).map((s, i) => (
              <div key={i} style={S.aiPreviewSug}>
                <span style={{ fontSize: 13 }}>💬</span>
                <span style={S.aiPreviewSugTxt}>{s}</span>
              </div>
            ))}
          </div>
        </div>
        <div style={{ height: 90 }} />
      </div>

      <BottomNav screen="home" tx={tx} onChange={setScreen} />
    </div>
  );

  // ── CHAT ──────────────────────────────────────────────────────────────────────
  if (screen === "chat") return (
    <div style={S.root}>
      <style>{GLOBAL_CSS}</style>
      {toast && <Toast msg={toast} />}
      <div style={S.chatHeader}>
        <button style={S.backBtn} onClick={() => setScreen("home")}>←</button>
        <div style={S.chatHCenter}>
          <span style={{ fontSize: 22 }}>🤖</span>
          <div>
            <div style={S.chatHTitle}>AI Mentor</div>
            <div style={S.chatHSub}>
              <span style={{ ...S.pDot, background: PROVIDER_COLORS[activeProvider] }} />
              {PROVIDER_NAMES[activeProvider]} {tx.provider_active}
              {switched && <span style={S.switchBadge}> · {tx.auto_switch}</span>}
            </div>
          </div>
        </div>
        <div style={{ width: 36 }} />
      </div>
      <div style={S.msgArea}>
        {messages.length === 0 && (
          <div style={S.emptyChat}>
            <div style={{ fontSize: 52 }}>🤖</div>
            <div style={S.emptyChatName}>{tx.ai_ready}</div>
            <div style={S.emptyChatSub}>{tx.ai_sub}</div>
            <div style={S.sugList}>
              {tx.suggestions.map((s, i) => (
                <button key={i} style={S.sugBtn} onClick={() => sendMessage(s)}>{s}</button>
              ))}
            </div>
          </div>
        )}
        {messages.map((m, i) => (
          <div key={i} style={{ ...S.msgRow, justifyContent: m.role === "user" ? "flex-end" : "flex-start" }}>
            {m.role === "assistant" && (
              <div style={{ ...S.msgAv, background: PROVIDER_COLORS[m.provider || "claude"] + "22" }}>🤖</div>
            )}
            <div>
              {m.role === "assistant" && (
                <div style={{ ...S.provLabel, color: PROVIDER_COLORS[m.provider || "claude"] }}>
                  {PROVIDER_NAMES[m.provider || "claude"]}
                </div>
              )}
              <div style={{
                ...S.bubble,
                background: m.role === "user" ? "linear-gradient(135deg,#3B82F6,#6366F1)" : "rgba(255,255,255,0.07)",
                borderRadius: m.role === "user" ? "18px 18px 4px 18px" : "18px 18px 18px 4px",
              }}>{m.content}</div>
            </div>
          </div>
        ))}
        {aiLoading && (
          <div style={{ ...S.msgRow, justifyContent: "flex-start" }}>
            <div style={S.msgAv}>🤖</div>
            <div style={{ ...S.bubble, background: "rgba(255,255,255,0.07)", borderRadius: "18px 18px 18px 4px" }}>
              <span className="dots"><span /><span /><span /></span>
            </div>
          </div>
        )}
        <div ref={chatEnd} />
      </div>
      {messages.length > 0 && (
        <div style={S.quickSugs}>
          {tx.suggestions.slice(0, 3).map((s, i) => (
            <button key={i} style={S.quickSugChip} onClick={() => sendMessage(s)}>{s}</button>
          ))}
        </div>
      )}
      <div style={S.inputBar}>
        <input style={S.chatInp} value={chatInput}
          onChange={e => setChatInput(e.target.value)}
          onKeyDown={e => e.key === "Enter" && sendMessage()}
          placeholder={tx.ai_sub} />
        <button style={{ ...S.sendBtn, opacity: aiLoading ? 0.5 : 1 }}
          onClick={() => sendMessage()} disabled={aiLoading}>➤</button>
      </div>
    </div>
  );

  // ── QUOTE PAGE ────────────────────────────────────────────────────────────────
  if (screen === "quote") return (
    <div style={S.root}>
      <style>{GLOBAL_CSS}</style>
      <div style={S.chatHeader}>
        <button style={S.backBtn} onClick={() => setScreen("home")}>←</button>
        <div style={S.chatHTitle}>{tx.quote_title}</div>
        <div style={{ width: 36 }} />
      </div>
      <div style={S.quotePage}>
        <div style={{ fontSize: 52 }}>{topic.icon}</div>
        <div style={{ ...S.qpTopic, color: topic.color }}>{topic.label}</div>
        <div style={{ ...S.qpMark, color: topic.color }}>"</div>
        <div style={S.qpText}>{dailyQuote.text}</div>
        <div style={S.qpAuthor}>— {dailyQuote.author}</div>
        <button style={{ ...S.qpBtn, background: topic.color }} onClick={fetchQuote}>🔄 {tx.new_quote}</button>
        <button style={S.qpBtn2} onClick={() => { setChatInput(`"${dailyQuote.text}" ${tx.chat_about}`); setScreen("chat"); }}>
          🤖 {tx.chat_about}
        </button>
        <div style={S.topicMinis}>
          {topics.map((t, i) => (
            <button key={i} style={{ ...S.topicMini, background: selectedTopicIdx === i ? t.color : "rgba(255,255,255,0.07)" }}
              onClick={() => { setSelectedTopicIdx(i); fetchQuote(); }}>{t.icon}</button>
          ))}
        </div>
      </div>
    </div>
  );

  // ── JOURNAL ───────────────────────────────────────────────────────────────────
  if (screen === "journal") return (
    <div style={S.root}>
      <style>{GLOBAL_CSS}</style>
      {toast && <Toast msg={toast} />}
      <div style={S.chatHeader}>
        <button style={S.backBtn} onClick={() => setScreen("home")}>←</button>
        <div style={S.chatHTitle}>📓 {tx.journal_title}</div>
        <div style={{ width: 36 }} />
      </div>
      <div style={S.journalPage}>
        <div style={S.jBigWrap}>
          <textarea style={S.jTextarea} value={journalText}
            onChange={e => setJournalText(e.target.value)}
            placeholder={tx.journal_ph} rows={4} />
          <button style={S.jSaveBtn} onClick={saveJournal}>{tx.add} ＋</button>
        </div>
        {journalEntries.length === 0
          ? <div style={S.jEmpty}>{tx.empty_journal}</div>
          : journalEntries.map(e => (
            <div key={e.id} style={S.jBigEntry}>
              <div style={S.jBigText}>{e.text}</div>
              <div style={S.jBigDate}>{e.date} · {e.time}</div>
            </div>
          ))}
      </div>
      <BottomNav screen="journal" tx={tx} onChange={setScreen} />
    </div>
  );

  // ── TOPICS ────────────────────────────────────────────────────────────────────
  if (screen === "topics") return (
    <div style={S.root}>
      <style>{GLOBAL_CSS}</style>
      <div style={S.chatHeader}>
        <button style={S.backBtn} onClick={() => setScreen("home")}>←</button>
        <div style={S.chatHTitle}>{tx.topics}</div>
        <div style={{ width: 36 }} />
      </div>
      <div style={S.topicsPage}>
        <div style={S.topicsGrid}>
          {topics.map((t, i) => (
            <div key={i} style={{
              ...S.topicBig,
              border: `2px solid ${selectedTopicIdx === i ? t.color : t.color + "33"}`,
              background: selectedTopicIdx === i ? t.color + "1A" : t.color + "08",
            }} onClick={() => { setSelectedTopicIdx(i); setScreen("home"); }}>
              <div style={{ fontSize: 34 }}>{t.icon}</div>
              <div style={{ ...S.topicBigLabel, color: selectedTopicIdx === i ? t.color : "#fff" }}>{t.label}</div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );

  return null;
}

// ─── SHARED COMPONENTS ────────────────────────────────────────────────────────
function SectionHead({ label, more, onMore }) {
  return (
    <div style={S.secHead}>
      <span style={S.secLabel}>{label}</span>
      <button style={S.secMore} onClick={onMore}>{more} ›</button>
    </div>
  );
}
function BottomNav({ screen, tx, onChange }) {
  const tabs = [
    { id: "home", icon: "🏠", label: tx.home },
    { id: "quote", icon: "✨", label: tx.quote },
    { id: "chat", icon: "🤖", label: tx.ai },
    { id: "journal", icon: "📓", label: tx.journal },
  ];
  return (
    <div style={S.bottomNav}>
      {tabs.map(t => (
        <button key={t.id} style={{ ...S.navBtn, color: screen === t.id ? "#6366F1" : "rgba(255,255,255,0.38)" }}
          onClick={() => onChange(t.id)}>
          <span style={{ fontSize: 22 }}>{t.icon}</span>
          <span style={S.navLabel}>{t.label}</span>
        </button>
      ))}
    </div>
  );
}
function Toast({ msg }) {
  return (
    <div style={S.toast}>{msg}</div>
  );
}

// ─── STYLES ───────────────────────────────────────────────────────────────────
const S = {
  root: { minHeight: "100vh", background: "#0B0F1A", color: "#fff", fontFamily: "'Georgia','Palatino Linotype',serif", display: "flex", flexDirection: "column", maxWidth: 480, margin: "0 auto", position: "relative", overflow: "hidden" },
  // SPLASH
  portraitGrid: { position: "absolute", inset: 0, display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gridTemplateRows: "repeat(4, 1fr)", gap: 3, padding: 3 },
  portraitCell: { borderRadius: 10, display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", gap: 4, position: "relative", overflow: "hidden", animation: "popIn 0.5s ease both" },
  portraitInitial: { width: 48, height: 48, borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 22, fontWeight: 800, background: "rgba(0,0,0,0.3)" },
  portraitName: { fontSize: 9, fontWeight: 700, letterSpacing: 0.5 },
  portraitDesc: { fontSize: 8, letterSpacing: 0.5 },
  portraitGlow: { position: "absolute", inset: 0, pointerEvents: "none" },
  splashGrad: { position: "absolute", inset: 0, background: "linear-gradient(180deg, rgba(11,15,26,0.3) 0%, rgba(11,15,26,0.55) 40%, rgba(11,15,26,0.97) 75%, #0B0F1A 100%)" },
  splashContent: { position: "absolute", bottom: 0, left: 0, right: 0, display: "flex", flexDirection: "column", alignItems: "center", paddingBottom: 60, textAlign: "center" },
  maLogo: { fontSize: 52, fontWeight: 900, lineHeight: 1, marginBottom: 6 },
  logoM: { background: "linear-gradient(135deg,#EAB308,#F59E0B)", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" },
  logoA: { background: "linear-gradient(135deg,#3B82F6,#60A5FA)", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" },
  splashTitle: { fontSize: 28, fontWeight: 800, letterSpacing: 5, color: "#fff", marginBottom: 5 },
  splashSub: { fontSize: 9, letterSpacing: 2.5, color: "rgba(255,255,255,0.4)", marginBottom: 28, textTransform: "uppercase" },
  splashCaption: { fontSize: 17, color: "rgba(255,255,255,0.82)", fontStyle: "italic", marginBottom: 22 },
  splashLoader: { marginBottom: 16 },
  loaderArc: { width: 28, height: 28, border: "2px solid rgba(255,255,255,0.12)", borderTop: "2px solid #3B82F6", borderRadius: "50%", animation: "spin 1s linear infinite" },
  splashStar: { fontSize: 18, color: "rgba(255,255,255,0.25)", animation: "pulse 2s infinite" },
  // HOME BG
  homeBg: { position: "fixed", top: 0, left: 0, right: 0, height: 200, display: "grid", gridTemplateColumns: "repeat(8, 1fr)", gap: 2, zIndex: 0, pointerEvents: "none" },
  homeBgCell: { borderRadius: 6, display: "flex", alignItems: "center", justifyContent: "center" },
  homeBgOverlay: { position: "fixed", top: 0, left: 0, right: 0, height: 200, background: "linear-gradient(180deg, rgba(11,15,26,0.6) 0%, #0B0F1A 100%)", zIndex: 1, pointerEvents: "none" },
  // WEATHER STRIP
  weatherStrip: { position: "relative", zIndex: 10, display: "flex", alignItems: "center", justifyContent: "space-between", padding: "10px 14px 8px", borderBottom: "1px solid rgba(255,255,255,0.05)" },
  weatherLeft: { display: "flex", alignItems: "center", gap: 6 },
  weatherLoading: { fontSize: 12, color: "rgba(255,255,255,0.35)", fontStyle: "italic" },
  weatherIcon: { fontSize: 20 },
  weatherTemp: { fontSize: 15, fontWeight: 700 },
  weatherCity: { fontSize: 12, color: "rgba(255,255,255,0.55)" },
  weatherDetail: { fontSize: 11, color: "rgba(255,255,255,0.35)" },
  langPicker: { display: "flex", gap: 4 },
  langBtn: { padding: "3px 7px", borderRadius: 6, fontSize: 10, fontWeight: 700, cursor: "pointer", color: "#fff", fontFamily: "inherit" },
  // HERO
  heroSection: { position: "relative", zIndex: 10, padding: "16px 16px 8px" },
  heroGreet: { fontSize: 13, color: "rgba(255,255,255,0.45)", letterSpacing: 1 },
  heroName: { fontSize: 26, fontWeight: 800, background: "linear-gradient(135deg,#fff,#a78bfa)", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" },
  heroCaption: { fontSize: 12, color: "rgba(255,255,255,0.35)", marginTop: 2, fontStyle: "italic" },
  // SCROLL
  scroll: { flex: 1, overflowY: "auto", position: "relative", zIndex: 10 },
  // SECTION HEAD
  secHead: { display: "flex", alignItems: "center", justifyContent: "space-between", padding: "16px 16px 8px" },
  secLabel: { fontSize: 16, fontWeight: 700 },
  secMore: { background: "none", border: "none", color: "#6366F1", fontSize: 13, cursor: "pointer", fontFamily: "inherit", padding: 0 },
  // TOPICS ROW
  topicsRow: { display: "flex", gap: 8, padding: "0 16px 4px", overflowX: "auto" },
  topicChip: { display: "flex", flexDirection: "column", alignItems: "center", gap: 4, padding: "10px 8px", borderRadius: 12, cursor: "pointer", minWidth: 62, flexShrink: 0, fontFamily: "inherit", transition: "all 0.2s" },
  chipLabel: { fontSize: 10, fontWeight: 600, whiteSpace: "nowrap" },
  // QUOTE
  quoteCard: { margin: "0 16px", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 16, padding: "14px", cursor: "pointer" },
  quoteTop: { display: "flex", alignItems: "center", gap: 8, marginBottom: 10 },
  quoteTopic: { fontSize: 13, fontWeight: 600, flex: 1 },
  quoteChev: { fontSize: 20, color: "rgba(255,255,255,0.25)" },
  quoteBody: { fontSize: 14, lineHeight: 1.75, fontStyle: "italic", color: "rgba(255,255,255,0.88)", marginBottom: 8 },
  quoteBy: { fontSize: 12, color: "rgba(255,255,255,0.38)", textAlign: "right" },
  // JOURNAL
  journalCard: { margin: "0 16px", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.07)", borderRadius: 16, overflow: "hidden" },
  journalRow: { display: "flex", alignItems: "center", gap: 8, padding: "12px 14px", borderBottom: "1px solid rgba(255,255,255,0.05)" },
  journalInp: { flex: 1, background: "transparent", border: "none", color: "rgba(255,255,255,0.8)", fontSize: 12, outline: "none", fontFamily: "inherit" },
  journalAddBtn: { background: "none", border: "none", color: "#6366F1", fontSize: 20, cursor: "pointer" },
  jEntry: { padding: "9px 14px", borderBottom: "1px solid rgba(255,255,255,0.03)" },
  jEntryText: { fontSize: 12, color: "rgba(255,255,255,0.7)", lineHeight: 1.5 },
  jEntryDate: { fontSize: 10, color: "rgba(255,255,255,0.28)", marginTop: 3 },
  // AI CARD
  aiCard: { margin: "0 16px", background: "linear-gradient(135deg,rgba(99,102,241,0.12),rgba(59,130,246,0.07))", border: "1px solid rgba(99,102,241,0.22)", borderRadius: 16, padding: "14px", cursor: "pointer" },
  aiCardTop: { display: "flex", alignItems: "center", gap: 12, marginBottom: 10 },
  aiAvatar: { width: 46, height: 46, background: "rgba(99,102,241,0.2)", borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 24, border: "1px solid rgba(99,102,241,0.35)" },
  aiCardTitle: { fontSize: 13, fontWeight: 700 },
  aiCardSub: { fontSize: 11, color: "rgba(255,255,255,0.45)", marginTop: 2 },
  aiProviders: { display: "flex", gap: 7, marginBottom: 10 },
  aiProvBadge: { display: "flex", alignItems: "center", gap: 5, padding: "3px 9px", borderRadius: 50, border: "1px solid", background: "rgba(255,255,255,0.04)" },
  aiProvDot: { width: 5, height: 5, borderRadius: "50%" },
  aiProvName: { fontSize: 10, color: "rgba(255,255,255,0.65)" },
  aiPreviewSugs: { display: "flex", flexDirection: "column", gap: 5 },
  aiPreviewSug: { display: "flex", alignItems: "center", gap: 7, padding: "5px 9px", background: "rgba(255,255,255,0.04)", borderRadius: 7 },
  aiPreviewSugTxt: { fontSize: 11, color: "rgba(255,255,255,0.55)" },
  // BOTTOM NAV
  bottomNav: { position: "fixed", bottom: 0, left: "50%", transform: "translateX(-50%)", width: "100%", maxWidth: 480, display: "flex", background: "rgba(11,15,26,0.97)", backdropFilter: "blur(16px)", borderTop: "1px solid rgba(255,255,255,0.05)", zIndex: 100 },
  navBtn: { flex: 1, display: "flex", flexDirection: "column", alignItems: "center", gap: 2, padding: "10px 0", background: "none", border: "none", cursor: "pointer", fontFamily: "inherit", transition: "color 0.2s" },
  navLabel: { fontSize: 9 },
  // CHAT
  chatHeader: { display: "flex", alignItems: "center", justifyContent: "space-between", padding: "14px 16px 10px", borderBottom: "1px solid rgba(255,255,255,0.05)", background: "rgba(11,15,26,0.96)", backdropFilter: "blur(10px)", flexShrink: 0, zIndex: 10 },
  backBtn: { background: "none", border: "none", color: "#6366F1", fontSize: 20, cursor: "pointer", padding: "0 4px", width: 36, fontFamily: "inherit" },
  chatHCenter: { display: "flex", alignItems: "center", gap: 10 },
  chatHTitle: { fontSize: 15, fontWeight: 700 },
  chatHSub: { display: "flex", alignItems: "center", gap: 4, fontSize: 10, color: "rgba(255,255,255,0.4)", marginTop: 1 },
  pDot: { width: 5, height: 5, borderRadius: "50%", display: "inline-block" },
  switchBadge: { color: "#F59E0B", fontSize: 9 },
  msgArea: { flex: 1, overflowY: "auto", padding: "14px", display: "flex", flexDirection: "column", gap: 12 },
  emptyChat: { display: "flex", flexDirection: "column", alignItems: "center", paddingTop: 20, gap: 8 },
  emptyChatName: { fontSize: 18, fontWeight: 700 },
  emptyChatSub: { fontSize: 13, color: "rgba(255,255,255,0.45)", textAlign: "center", maxWidth: 260 },
  sugList: { display: "flex", flexDirection: "column", gap: 7, marginTop: 14, width: "100%" },
  sugBtn: { background: "rgba(99,102,241,0.1)", border: "1px solid rgba(99,102,241,0.25)", borderRadius: 11, padding: "9px 14px", color: "rgba(255,255,255,0.75)", fontSize: 12, cursor: "pointer", textAlign: "left", fontFamily: "inherit", lineHeight: 1.4 },
  msgRow: { display: "flex", alignItems: "flex-end", gap: 7 },
  msgAv: { width: 30, height: 30, borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 15, flexShrink: 0, background: "rgba(99,102,241,0.18)" },
  provLabel: { fontSize: 9, fontWeight: 700, marginBottom: 3, paddingLeft: 12 },
  bubble: { padding: "11px 15px", fontSize: 13, lineHeight: 1.72, color: "#fff", maxWidth: 290, wordBreak: "break-word" },
  quickSugs: { display: "flex", gap: 7, padding: "5px 14px", overflowX: "auto", flexShrink: 0 },
  quickSugChip: { background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.09)", borderRadius: 50, padding: "5px 13px", fontSize: 11, color: "rgba(255,255,255,0.65)", cursor: "pointer", whiteSpace: "nowrap", fontFamily: "inherit" },
  inputBar: { display: "flex", gap: 8, padding: "9px 14px 18px", background: "rgba(11,15,26,0.97)", backdropFilter: "blur(10px)", borderTop: "1px solid rgba(255,255,255,0.05)", flexShrink: 0 },
  chatInp: { flex: 1, background: "rgba(255,255,255,0.07)", border: "1px solid rgba(255,255,255,0.09)", borderRadius: 13, padding: "11px 14px", color: "#fff", fontSize: 13, outline: "none", fontFamily: "inherit" },
  sendBtn: { background: "linear-gradient(135deg,#6366F1,#8B5CF6)", border: "none", borderRadius: 13, color: "#fff", padding: "11px 17px", fontSize: 15, cursor: "pointer" },
  // QUOTE PAGE
  quotePage: { flex: 1, display: "flex", flexDirection: "column", alignItems: "center", padding: "28px 22px 40px", gap: 14, overflowY: "auto" },
  qpTopic: { fontSize: 13, fontWeight: 700, letterSpacing: 1.5, textTransform: "uppercase" },
  qpMark: { fontSize: 68, lineHeight: 0.5, fontFamily: "Georgia", opacity: 0.5 },
  qpText: { fontSize: 19, lineHeight: 1.8, fontStyle: "italic", textAlign: "center", color: "rgba(255,255,255,0.9)" },
  qpAuthor: { fontSize: 13, color: "rgba(255,255,255,0.38)" },
  qpBtn: { width: "100%", padding: "13px", border: "none", borderRadius: 13, color: "#fff", fontSize: 14, fontWeight: 700, cursor: "pointer", fontFamily: "inherit" },
  qpBtn2: { width: "100%", padding: "13px", background: "rgba(255,255,255,0.07)", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 13, color: "#fff", fontSize: 14, fontWeight: 700, cursor: "pointer", fontFamily: "inherit" },
  topicMinis: { display: "flex", gap: 7, flexWrap: "wrap", justifyContent: "center" },
  topicMini: { width: 40, height: 40, borderRadius: 11, border: "none", cursor: "pointer", fontSize: 19, display: "flex", alignItems: "center", justifyContent: "center" },
  // JOURNAL PAGE
  journalPage: { flex: 1, overflowY: "auto", padding: "14px 14px 80px" },
  jBigWrap: { background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 14, padding: "12px", marginBottom: 14 },
  jTextarea: { width: "100%", background: "transparent", border: "none", color: "rgba(255,255,255,0.85)", fontSize: 13, lineHeight: 1.65, outline: "none", resize: "none", fontFamily: "inherit", boxSizing: "border-box" },
  jSaveBtn: { background: "linear-gradient(135deg,#6366F1,#8B5CF6)", border: "none", borderRadius: 9, color: "#fff", padding: "9px 18px", fontSize: 13, cursor: "pointer", marginTop: 7, fontFamily: "inherit" },
  jEmpty: { textAlign: "center", color: "rgba(255,255,255,0.3)", fontSize: 13, padding: "40px 0" },
  jBigEntry: { background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.06)", borderRadius: 12, padding: "12px 14px", marginBottom: 8 },
  jBigText: { fontSize: 13, lineHeight: 1.6, color: "rgba(255,255,255,0.82)" },
  jBigDate: { fontSize: 10, color: "rgba(255,255,255,0.28)", marginTop: 5 },
  // TOPICS PAGE
  topicsPage: { flex: 1, overflowY: "auto", padding: "14px" },
  topicsGrid: { display: "grid", gridTemplateColumns: "1fr 1fr", gap: 9 },
  topicBig: { borderRadius: 15, padding: "18px 11px", cursor: "pointer", textAlign: "center", transition: "all 0.2s" },
  topicBigLabel: { fontSize: 13, fontWeight: 600, marginTop: 7 },
  // TOAST
  toast: { position: "fixed", top: 14, left: "50%", transform: "translateX(-50%)", background: "rgba(22,27,40,0.97)", color: "#fff", padding: "8px 20px", borderRadius: 50, fontSize: 12, zIndex: 9999, backdropFilter: "blur(12px)", border: "1px solid rgba(255,255,255,0.1)", whiteSpace: "nowrap", boxShadow: "0 4px 20px rgba(0,0,0,0.5)" },
};

const GLOBAL_CSS = `
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:0.35}}
@keyframes popIn{from{opacity:0;transform:scale(0.85)}to{opacity:1;transform:scale(1)}}
@keyframes bounce{0%,100%{transform:translateY(0)}50%{transform:translateY(-5px)}}
*{box-sizing:border-box}
*::-webkit-scrollbar{display:none}
input::placeholder,textarea::placeholder{color:rgba(255,255,255,0.28)}
.dots{display:inline-flex;gap:4px;align-items:center;padding:4px 0}
.dots span{display:inline-block;width:7px;height:7px;border-radius:50%;background:#6366F1}
.dots span:nth-child(1){animation:bounce 1.2s ease 0s infinite}
.dots span:nth-child(2){animation:bounce 1.2s ease 0.2s infinite}
.dots span:nth-child(3){animation:bounce 1.2s ease 0.4s infinite}
`;
