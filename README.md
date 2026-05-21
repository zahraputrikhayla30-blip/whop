import React, { useState, useEffect } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { Sun, Moon, Calendar, BarChart2, Heart, Award, RefreshCw, Smile } from 'lucide-react';

// Data Mood & Animasi/Ekspresi Kucing (Menggunakan Kaomoji Lucu Jepang)
const MOODS = [
  { id: 'senang', label: 'Senang', emoji: '😸', cat: '(=•́ܫ•̀=)＊', color: 'bg-pink-200 text-pink-700', bg: 'from-pink-100 to-pink-200', quote: "Hari yang cerah untuk kucing yang luar biasa! Meow-velous!" },
  { id: 'sedih', label: 'Sedih', emoji: '😿', cat: '(🐾-ω-)__', color: 'bg-blue-200 text-blue-700', bg: 'from-blue-100 to-blue-200', quote: "Tidak apa-apa untuk bersedih. Sini, pelukan virtual dari Meong! 🐾" },
  { id: 'marah', label: 'Marah', emoji: '😾', cat: 'ヾ(=｀ω´=)ノ', color: 'bg-orange-200 text-orange-700', bg: 'from-orange-100 to-orange-200', quote: "Tenang... cakar di dalam dulu. Mari kita remas squishy kucing. 🐱" },
  { id: 'capek', label: 'Capek', emoji: '😾', cat: '(=‐ω‐=)zzZ', color: 'bg-purple-200 text-purple-700', bg: 'from-purple-100 to-purple-200', quote: "Kerja bagus hari ini! Waktunya meringkuk di kasur empuk. 🛌" },
  { id: 'semangat', label: 'Semangat', emoji: '😻', cat: '└(=^‥^=)┐', color: 'bg-yellow-200 text-yellow-700', bg: 'from-yellow-100 to-yellow-200', quote: "Nyan-tastic! Kamu bisa menaklukkan dunia hari ini! 🔥" },
];

const DAILY_QUOTES = [
  "Jangan lupa minum air dan makan camilan enak hari ini, Nyan! 🐟",
  "Kamu melakukan yang terbaik, aku bangga padamu! *purr purr* 🐾",
  "Setiap hari baru adalah kesempatan baru untuk mengejar tikus mainan! 🐭",
  "Jika dunia terasa berat, ingatlah ada kucing yang sedang tertidur lelap sekarang. 😸",
];

export default function App() {
  // Tema: 'pastel' (light) atau 'dark'
  const [theme, setTheme] = useState(() => localStorage.getItem('moodcat-theme') || 'pastel');
  const [history, setHistory] = useState(() => {
    const saved = localStorage.getItem('moodcat-history');
    return saved ? JSON.parse(saved) : {};
  });
  const [selectedMood, setSelectedMood] = useState(null);
  const [randomQuote, setRandomQuote] = useState('');

  // Sinkronisasi Tema & LocalStorage
  useEffect(() => {
    localStorage.setItem('moodcat-theme', theme);
    if (theme === 'dark') {
      document.documentElement.classList.add('dark');
    } else {
      document.documentElement.classList.remove('dark');
    }
  }, [theme]);

  useEffect(() => {
    localStorage.setItem('moodcat-history', JSON.stringify(history));
  }, [history]);

  useEffect(() => {
    // Set quote acak saat pertama kali dibuka
    setRandomQuote(DAILY_QUOTES[Math.floor(Math.random() * DAILY_QUOTES.length)]);
  }, []);

  // Mendapatkan tanggal 7 hari terakhir (Mingguan)
  const getPastSevenDays = () => {
    const days = [];
    for (let i = 6; i >= 0; i--) {
      const d = new Date();
      d.setDate(d.getDate() - i);
      days.push({
        dateStr: d.toISOString().split('T')[0],
        dayName: d.toLocaleDateString('id-ID', { weekday: 'short' }),
        dayNum: d.getDate(),
      });
    }
    return days;
  };

  const currentDays = getPastSevenDays();
  const todayStr = new Date().toISOString().split('T')[0];

  // Catat Mood
  const handleMoodSelect = (mood) => {
    setSelectedMood(mood);
    setHistory(prev => ({
      ...prev,
      [todayStr]: mood.id
    }));
    if (mood.quote) {
      setRandomQuote(mood.quote);
    }
  };

  // Hitung statistik mood untuk chart sederhana
  const getStats = () => {
    const counts = { senang: 0, sedih: 0, marah: 0, capek: 0, semangat: 0 };
    Object.values(history).forEach(mId => {
      if (counts[mId] !== undefined) counts[mId]++;
    });
    return counts;
  };

  const stats = getStats();
  const totalLogs = Object.values(history).length || 1;

  return (
    <div className={`min-h-screen font-sans transition-colors duration-500 ${
      theme === 'dark' 
        ? 'bg-slate-900 text-slate-100' 
        : 'bg-gradient-to-tr from-pink-50 via-cream-50 to-blue-50 text-slate-700'
    }`}>
      
      {/* HEADER */}
      <header className="max-w-4xl mx-auto px-4 py-6 flex justify-between items-center">
        <motion.div 
          className="flex items-center gap-3"
          whileHover={{ scale: 1.05 }}
        >
          <span className="text-4xl animate-bounce">🐱</span>
          <div>
            <h1 className="text-2xl font-bold tracking-wide font-mono bg-gradient-to-r from-pink-500 to-purple-500 bg-clip-text text-transparent">
              Mood Cat
            </h1>
            <p className="text-xs text-slate-400 dark:text-slate-500">Nyan-tastic Mood Tracker</p>
          </div>
        </motion.div>

        {/* Toggle Mode */}
        <button
          onClick={() => setTheme(theme === 'pastel' ? 'dark' : 'pastel')}
          className="p-3 rounded-full bg-white/40 dark:bg-slate-800/40 backdrop-blur-md border border-white/20 dark:border-slate-700/50 shadow-lg hover:bg-white/60 transition-all text-pink-500 dark:text-yellow-400"
        >
          {theme === 'pastel' ? <Moon size={20} /> : <Sun size={20} />}
        </button>
      </header>

      {/* MAIN CONTAINER */}
      <main className="max-w-4xl mx-auto px-4 pb-12 grid grid-cols-1 md:grid-cols-3 gap-6">
        
        {/* KOLOM KIRI & TENGAH: Tracker & Cat */}
        <div className="md:col-span-2 space-y-6">
          
          {/* CARD UTAMA: INPUT MOOD */}
          <section className="p-6 rounded-3xl bg-white/60 dark:bg-slate-800/60 backdrop-blur-lg border border-white/40 dark:border-slate-700/40 shadow-xl">
            <h2 className="text-xl font-bold mb-2 flex items-center gap-2">
              <Heart className="text-pink-500 fill-pink-500" size={18} /> 
              Bagaimana perasaanmu saat ini, Nyan?
            </h2>
            <p className="text-sm text-slate-500 dark:text-slate-400 mb-6">Pilih satu emosi untuk dicatat hari ini.</p>
            
            {/* Grid Tombol Mood */}
            <div className="grid grid-cols-5 gap-2 sm:gap-4">
              {MOODS.map((m) => (
                <motion.button
                  key={m.id}
                  whileHover={{ scale: 1.1, y: -4 }}
                  whileTap={{ scale: 0.95 }}
                  onClick={() => handleMoodSelect(m)}
                  className={`flex flex-col items-center p-3 rounded-2xl border transition-all ${
                    history[todayStr] === m.id
                      ? `${m.color} border-transparent ring-4 ring-pink-300 dark:ring-pink-700 font-bold shadow-md`
                      : 'bg-white/80 dark:bg-slate-700/80 border-slate-200/60 dark:border-slate-600/60 hover:shadow-md'
                  }`}
                >
                  <span className="text-3xl mb-1 filter drop-shadow-sm">{m.emoji}</span>
                  <span className="text-xs font-medium">{m.label}</span>
                </motion.button>
              ))}
            </div>
          </section>

          {/* AREA ANIMASI KUCING */}
          <section className="p-8 rounded-3xl bg-gradient-to-b from-white/40 to-white/10 dark:from-slate-800/40 dark:to-slate-800/10 backdrop-blur-lg border border-white/30 dark:border-slate-700/30 text-center relative overflow-hidden min-h-[220px] flex flex-col justify-center items-center shadow-inner">
            <AnimatePresence mode="wait">
              {selectedMood ? (
                <motion.div
                  key={selectedMood.id}
                  initial={{ opacity: 0, y: 20, scale: 0.8 }}
                  animate={{ opacity: 1, y: 0, scale: 1 }}
                  exit={{ opacity: 0, y: -20, scale: 0.8 }}
                  transition={{ type: "spring", stiffness: 100 }}
                  className="space-y-4"
                >
                  {/* Micro Interaction: Kucing Bergetar/Melompat halus */}
                  <motion.div 
                    animate={{ 
                      y: selectedMood.id === 'semangat' ? [0, -15, 0] : [0, -4, 0],
                      rotate: selectedMood.id === 'marah' ? [-2, 2, -2] : 0
                    }}
                    transition={{ repeat: Infinity, duration: selectedMood.id === 'capek' ? 3 : 1.5, ease: "easeInOut" }}
                    className="text-4xl sm:text-5xl font-mono font-bold text-pink-600 dark:text-pink-400 tracking-wider"
                  >
                    {selectedMood.cat}
                  </motion.div>
                  <p className="text-xs bg-pink-100 text-pink-700 dark:bg-pink-900/40 dark:text-pink-300 px-3 py-1 rounded-full font-semibold">
                    Kucingmu sedang merasa: {selectedMood.label}!
                  </p>
                </motion.div>
              ) : (
                <motion.div 
                  key="idle"
                  className="space-y-3 text-slate-400 dark:text-slate-500"
                  animate={{ y: [0, -5, 0] }}
                  transition={{ repeat: Infinity, duration: 2.5, ease: "easeInOut" }}
                >
                  <div className="text-5xl font-mono">(=•́ܫ•̀=)</div>
                  <p className="text-sm italic">Ketuk mood di atas untuk melihat ekspresi si Meong~</p>
                </motion.div>
              )}
            </AnimatePresence>
          </section>

          {/* KALENDER MINGGUAN */}
          <section className="p-6 rounded-3xl bg-white/60 dark:bg-slate-800/60 backdrop-blur-lg border border-white/40 dark:border-slate-700/40 shadow-xl">
            <h2 className="text-md font-bold mb-4 flex items-center gap-2">
              <Calendar size={18} className="text-blue-400" /> Jurnal Kucing Minggu Ini
            </h2>
            <div className="grid grid-cols-7 gap-2">
              {currentDays.map((day) => {
                const dayMoodId = history[day.dateStr];
                const dayMood = MOODS.find(m => m.id === dayMoodId);
                const isToday = day.dateStr === todayStr;

                return (
                  <div 
                    key={day.dateStr} 
                    className={`p-2 rounded-2xl flex flex-col items-center justify-between min-h-[85px] border ${
                      isToday 
                        ? 'border-pink-400 bg-pink-50/50 dark:bg-pink-950/20' 
                        : 'border-slate-100 dark:border-slate-700/50 bg-white/30 dark:bg-slate-900/30'
                    }`}
                  >
                    <span className="text-[10px] uppercase font-bold text-slate-400 dark:text-slate-500">{day.dayName}</span>
                    <div className="w-10 h-10 my-1 rounded-full flex items-center justify-center text-xl bg-slate-100/50 dark:bg-slate-800/50 shadow-inner">
                      {dayMood ? dayMood.emoji : '🐾'}
                    </div>
                    <span className={`text-xs font-bold rounded-full w-5 h-5 flex items-center justify-center ${isToday ? 'bg-pink-500 text-white' : 'text-slate-600 dark:text-slate-400'}`}>
                      {day.dayNum}
                    </span>
                  </div>
                );
              })}
            </div>
          </section>
        </div>

        {/* KOLOM KANAN: Quotes & Statistik */}
        <div className="space-y-6">
          
          {/* CARD QUOTES */}
          <section className="p-6 rounded-3xl bg-gradient-to-br from-pink-400 to-purple-400 text-white shadow-xl relative overflow-hidden">
            {/* Background pattern bola benang */}
            <div className="absolute right-[-10px] bottom-[-10px] text-8xl opacity-10 pointer-events-none">🧶</div>
            <div className="flex items-center gap-2 mb-3">
              <Award size={18} />
              <h2 className="text-xs font-bold tracking-widest uppercase">Kotak Motivasi Meong</h2>
            </div>
            <p className="text-sm font-medium leading-relaxed italic">
              "{randomQuote}"
            </p>
          </section>

          {/* CARD STATISTIK */}
          <section className="p-6 rounded-3xl bg-white/60 dark:bg-slate-800/60 backdrop-blur-lg border border-white/40 dark:border-slate-700/40 shadow-xl">
            <h2 className="text-md font-bold mb-4 flex items-center gap-2">
              <BarChart2 size={18} className="text-purple-400" /> Analisis Purr-fect
            </h2>
            
            <div className="space-y-3">
              {MOODS.map(m => {
                const count = stats[m.id] || 0;
                const percentage = Math.round((count / totalLogs) * 100);

                return (
                  <div key={m.id} className="space-y-1">
                    <div className="flex justify-between text-xs font-medium">
                      <span className="flex items-center gap-1"><span>{m.emoji}</span> {m.label}</span>
                      <span className="text-slate-400">{count} kali</span>
                    </div>
                    {/* Bar Statis */}
                    <div className="w-full bg-slate-200/50 dark:bg-slate-700/50 h-2 rounded-full overflow-hidden">
                      <motion.div 
                        initial={{ width: 0 }}
                        animate={{ width: `${count ? percentage : 0}%` }}
                        transition={{ duration: 0.8, ease: "easeOut" }}
                        className={`h-full rounded-full bg-gradient-to-r ${
                          m.id === 'senang' ? 'from-pink-400 to-pink-300' :
                          m.id === 'sedih' ? 'from-blue-400 to-blue-300' :
                          m.id === 'marah' ? 'from-orange-400 to-orange-300' :
                          m.id === 'capek' ? 'from-purple-400 to-purple-300' :
                          'from-yellow-400 to-yellow-300'
                        }`}
                      />
                    </div>
                  </div>
                );
              })}
            </div>
          </section>

          {/* FOOTER MINI */}
          <footer className="text-center text-[11px] text-slate-400 dark:text-slate-500 pt-2">
            <p>© 2026 Mood Cat App • Dibuat dengan 💖 dan 🐟</p>
          </footer>

        </div>
      </main>
    </div>
  );
}
