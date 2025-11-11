/*
Football Training Portal - Single-file React app (App.jsx)

How to use / deploy to GitHub Pages (quick):
1. Create a new GitHub repository (public).
2. Add a React app using Vite or Create React App and replace the src/App.jsx with this file (or paste into your project's main component).
   - Quick Vite setup (recommended):
     npm create vite@latest my-portal -- --template react
     cd my-portal
     npm install
     Replace src/App.jsx with this file's contents (below) and run: npm run build
     Push to GitHub and enable GitHub Pages from the repository settings -> Pages -> Deploy from branch -> gh-pages (or use action). Or use GitHub Actions for automatic deploy.

Security note: This app uses localStorage for demonstration and offline use. Passwords are stored in localStorage in plain text (for simplicity). Do NOT use this approach for production or sensitive data.

Features implemented:
- Signup / Login (email + password)
- Dashboard with drills (general + position-specific)
- Log practice sessions (date, duration in hours, drill type, notes)
- Leaderboard computed from logged practice hours across all users (from localStorage)
- Interactive/motivational SVG graphics and simple animations
- Simple client-side persistence (localStorage)

Feel free to copy this into a React project (src/App.jsx) and run.
*/

import React, { useState, useEffect } from 'react';

const POSITIONS = [
  'Goalkeeper',
  'Defender',
  'Midfielder',
  'Forward',
];

const GENERAL_DRILLS = [
  'Warm-up & Mobility',
  'Passing & Receiving',
  'Dribbling',
  'Shooting',
  'Small-sided Games',
  'Fitness / Endurance',
  'Agility Ladders',
  'Ball Control',
];

const POSITION_DRILLS = {
  Goalkeeper: [
    'Shot-stopping',
    'Cross collection',
    'Distribution (throws, kicks)',
    '1v1 scenarios',
    'Sweeper-keeper drills',
  ],
  Defender: [
    'Tackling 1v1',
    'Heading & Clearances',
    'Defensive positioning',
    'Passing out from back',
  ],
  Midfielder: [
    'Vision & Switching play',
    'Control under pressure',
    'Through balls',
    'Box-to-box conditioning',
  ],
  Forward: [
    'Finishing & 1v1s',
    'Off-the-ball runs',
    'Header finishes',
    'Combination play in final third',
  ],
};

// localStorage keys
const LS_USERS = 'ft_users_v1';
const LS_CURRENT = 'ft_current_user_v1';

function readUsers() {
  try {
    const raw = localStorage.getItem(LS_USERS);
    return raw ? JSON.parse(raw) : {};
  } catch (e) {
    console.error('readUsers error', e);
    return {};
  }
}
function writeUsers(users) {
  localStorage.setItem(LS_USERS, JSON.stringify(users));
}

export default function App() {
  const [users, setUsers] = useState(() => readUsers());
  const [currentEmail, setCurrentEmail] = useState(() => localStorage.getItem(LS_CURRENT) || '');
  const [view, setView] = useState(currentEmail ? 'dashboard' : 'auth');

  useEffect(() => {
    writeUsers(users);
  }, [users]);

  useEffect(() => {
    if (currentEmail) localStorage.setItem(LS_CURRENT, currentEmail);
    else localStorage.removeItem(LS_CURRENT);
  }, [currentEmail]);

  const signup = ({ name, email, password }) => {
    if (!email || !password) return { ok: false, msg: 'Email & password required' };
    if (users[email]) return { ok: false, msg: 'Account already exists' };
    const newUsers = { ...users };
    newUsers[email] = { name: name || email.split('@')[0], password, logs: [] };
    setUsers(newUsers);
    setCurrentEmail(email);
    setView('dashboard');
    return { ok: true };
  };

  const login = ({ email, password }) => {
    const user = users[email];
    if (!user) return { ok: false, msg: 'No account found' };
    if (user.password !== password) return { ok: false, msg: 'Incorrect password' };
    setCurrentEmail(email);
    setView('dashboard');
    return { ok: true };
  };

  const logout = () => {
    setCurrentEmail('');
    setView('auth');
  };

  const addLog = (email, log) => {
    const newUsers = { ...users };
    newUsers[email].logs = newUsers[email].logs.concat(log);
    setUsers(newUsers);
  };

  const updateName = (email, name) => {
    const newUsers = { ...users };
    newUsers[email].name = name;
    setUsers(newUsers);
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-900 to-blue-900 text-white p-6">
      <div className="max-w-5xl mx-auto">
        <TopBar
          currentEmail={currentEmail}
          onLogout={logout}
          onGoHome={() => setView(currentEmail ? 'dashboard' : 'auth')}
        />

        {view === 'auth' && (
          <AuthView onSignup={signup} onLogin={login} onDemo={() => {
            // create demo user if not exists
            if (!users['demo@team.com']) {
              const demoUsers = { ...users };
              demoUsers['demo@team.com'] = { name: 'Demo Player', password: 'demo123', logs: [
                { date: '2025-11-01', hours: 1, drill: 'Dribbling', position: 'Forward', notes: 'Close control' },
                { date: '2025-11-02', hours: 0.5, drill: 'Passing & Receiving', position: 'Midfielder', notes: 'Short passes' },
              ] };
              setUsers(demoUsers);
            }
            setCurrentEmail('demo@team.com');
            setView('dashboard');
          }} />
        )}

        {view === 'dashboard' && currentEmail && (
          <Dashboard
            user={users[currentEmail]}
            email={currentEmail}
            users={users}
            onAddLog={(log) => addLog(currentEmail, log)}
            onUpdateName={(name) => updateName(currentEmail, name)}
            onLogout={logout}
          />
        )}

        <footer className="mt-8 text-center text-slate-300 text-sm">
          Built for team training • Local demo app (not for production)
        </footer>
      </div>
    </div>
  );
}

function TopBar({ currentEmail, onLogout, onGoHome }) {
  return (
    <div className="flex items-center justify-between mb-6">
      <div className="flex items-center space-x-3 cursor-pointer" onClick={onGoHome}>
        <svg width="44" height="44" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <circle cx="12" cy="12" r="10" stroke="url(#g)" strokeWidth="1.5" />
          <defs>
            <linearGradient id="g" x1="0" x2="1">
              <stop offset="0" stopColor="#00e0ff" />
              <stop offset="1" stopColor="#7c3aed" />
            </linearGradient>
          </defs>
        </svg>
        <div>
          <div className="font-bold text-lg">TeamTrain</div>
          <div className="text-xs text-slate-300">Train smarter, track together</div>
        </div>
      </div>

      <div className="flex items-center gap-4">
        {currentEmail ? (
          <div className="flex items-center gap-3">
            <div className="text-sm text-slate-200">{currentEmail}</div>
            <button className="px-3 py-1 rounded bg-slate-700 hover:bg-slate-600" onClick={onLogout}>Logout</button>
          </div>
        ) : (
          <div className="text-sm text-slate-400">Please sign up or login</div>
        )}
      </div>
    </div>
  );
}

function AuthView({ onSignup, onLogin, onDemo }) {
  const [isSignup, setIsSignup] = useState(false);
  return (
    <div className="grid md:grid-cols-2 gap-6 items-center">
      <div className="bg-white/5 p-6 rounded-lg shadow-inner">
        <h2 className="text-2xl font-bold mb-2">Football Training Portal</h2>
        <p className="text-slate-300 mb-4">Sign up or login to log your sessions, view drills, and compare on the leaderboard.</p>

        <MotivationalHero />

      </div>

      <div className="bg-white/5 p-6 rounded-lg">
        <div className="mb-4 flex gap-2">
          <button className={`flex-1 py-2 rounded ${isSignup ? 'bg-blue-600' : 'bg-slate-700'}`} onClick={() => setIsSignup(true)}>Sign Up</button>
          <button className={`flex-1 py-2 rounded ${!isSignup ? 'bg-blue-600' : 'bg-slate-700'}`} onClick={() => setIsSignup(false)}>Login</button>
        </div>
        {isSignup ? <SignupForm onSignup={onSignup} /> : <LoginForm onLogin={onLogin} />}

        <div className="mt-4 text-sm text-slate-300">
          <button className="underline" onClick={onDemo}>Try demo account</button>
        </div>
      </div>
    </div>
  );
}

function MotivationalHero() {
  return (
    <div className="mt-4">
      <svg viewBox="0 0 800 200" className="w-full h-40 mb-2" preserveAspectRatio="xMidYMid slice">
        <defs>
          <linearGradient id="sky" x1="0" x2="1">
            <stop offset="0" stopColor="#001219" />
            <stop offset="1" stopColor="#003049" />
          </linearGradient>
        </defs>
        <rect width="800" height="200" fill="url(#sky)" />
        <g transform="translate(20,20)">
          <text x="10" y="90" fill="#00e0ff" fontSize="32" fontWeight="700">Train hard. Play harder.</text>
          <text x="10" y="130" fill="#cbd5e1" fontSize="14">Log your sessions, track progress, and push your team forward.</text>
        </g>
      </svg>
    </div>
  );
}

function SignupForm({ onSignup }) {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [msg, setMsg] = useState('');
  const submit = () => {
    const res = onSignup({ name, email: email.trim().toLowerCase(), password });
    if (!res.ok) setMsg(res.msg);
  };
  return (
    <div>
      <input className="w-full p-2 mb-2 rounded bg-slate-800" placeholder="Full name" value={name} onChange={e => setName(e.target.value)} />
      <input className="w-full p-2 mb-2 rounded bg-slate-800" placeholder="Email" value={email} onChange={e => setEmail(e.target.value)} />
      <input type="password" className="w-full p-2 mb-2 rounded bg-slate-800" placeholder="Password" value={password} onChange={e => setPassword(e.target.value)} />
      <button className="w-full py-2 bg-gradient-to-r from-cyan-500 to-blue-600 rounded" onClick={submit}>Create Account</button>
      {msg && <div className="text-red-300 mt-2">{msg}</div>}
    </div>
  );
}

function LoginForm({ onLogin }) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [msg, setMsg] = useState('');
  const submit = () => {
    const res = onLogin({ email: email.trim().toLowerCase(), password });
    if (!res.ok) setMsg(res.msg);
  };
  return (
    <div>
      <input className="w-full p-2 mb-2 rounded bg-slate-800" placeholder="Email" value={email} onChange={e => setEmail(e.target.value)} />
      <input type="password" className="w-full p-2 mb-2 rounded bg-slate-800" placeholder="Password" value={password} onChange={e => setPassword(e.target.value)} />
      <button className="w-full py-2 bg-gradient-to-r from-cyan-500 to-blue-600 rounded" onClick={submit}>Login</button>
      {msg && <div className="text-red-300 mt-2">{msg}</div>}
    </div>
  );
}

function Dashboard({ user, email, users, onAddLog, onUpdateName, onLogout }) {
  const [tab, setTab] = useState('train');

  return (
    <div className="grid md:grid-cols-3 gap-6">
      <div className="md:col-span-2 space-y-6">
        <div className="bg-white/5 p-4 rounded">
          <div className="flex items-center justify-between">
            <div>
              <h2 className="text-xl font-bold">Welcome, {user?.name || email.split('@')[0]}</h2>
              <div className="text-sm text-slate-300 mt-1">Keep your training consistent — small steps every day.</div>
            </div>
            <div className="text-sm">
              <input className="p-1 rounded bg-slate-800 mr-2" placeholder="Update name" onBlur={(e) => onUpdateName(e.target.value)} />
              <button className="px-3 py-1 rounded bg-slate-700" onClick={onLogout}>Logout</button>
            </div>
          </div>
        </div>

        <div className="bg-white/5 p-4 rounded">
          <div className="flex gap-2 mb-4">
            <button className={`px-3 py-1 rounded ${tab==='train' ? 'bg-blue-600' : 'bg-slate-700'}`} onClick={() => setTab('train')}>Drills</button>
            <button className={`px-3 py-1 rounded ${tab==='log' ? 'bg-blue-600' : 'bg-slate-700'}`} onClick={() => setTab('log')}>Log Practice</button>
            <button className={`px-3 py-1 rounded ${tab==='history' ? 'bg-blue-600' : 'bg-slate-700'}`} onClick={() => setTab('history')}>My Sessions</button>
          </div>

          {tab === 'train' && <DrillsBoard />}
          {tab === 'log' && <LogForm onAdd={(log) => onAddLog(log)} />}
          {tab === 'history' && <SessionHistory logs={user.logs || []} />}
        </div>

        <div className="bg-white/5 p-4 rounded">
          <h3 className="text-lg font-semibold mb-2">Motivational Tip</h3>
          <p className="text-slate-300">Consistency beats intensity. 30–60 minutes of focused work, 5–6 days a week, will improve your game far more than occasional long sessions.</p>
        </div>
      </div>

      <div className="space-y-6">
        <div className="bg-white/5 p-4 rounded">
          <h3 className="text-lg font-semibold mb-3">Leaderboard</h3>
          <Leaderboard users={users} highlightEmail={email} />
        </div>

        <div className="bg-white/5 p-4 rounded">
          <h3 className="text-lg font-semibold mb-2">Quick Position Drills</h3>
          <div className="grid gap-2">
            {POSITIONS.map(pos => (
              <PositionCard key={pos} pos={pos} drills={POSITION_DRILLS[pos]} />
            ))}
          </div>
        </div>

      </div>
    </div>
  );
}

function DrillsBoard() {
  const [position, setPosition] = useState('Midfielder');
  return (
    <div>
      <div className="mb-3 flex items-center gap-3">
        <label className="text-sm text-slate-300">Select position:</label>
        <select value={position} onChange={e => setPosition(e.target.value)} className="p-1 rounded bg-slate-800">
          {POSITIONS.map(p => <option key={p} value={p}>{p}</option>)}
        </select>
      </div>

      <div className="grid md:grid-cols-2 gap-4">
        <div className="p-3 rounded bg-slate-800/40">
          <h4 className="font-semibold mb-2">General Drills</h4>
          <ul className="text-slate-200 list-disc ml-5">
            {GENERAL_DRILLS.map(d => <li key={d}>{d}</li>)}
          </ul>
        </div>

        <div className="p-3 rounded bg-slate-800/40">
          <h4 className="font-semibold mb-2">Position: {position}</h4>
          <ul className="text-slate-200 list-disc ml-5">
            {POSITION_DRILLS[position].map(d => <li key={d}>{d}</li>)}
          </ul>
        </div>
      </div>

      <div className="mt-4 p-3 rounded bg-gradient-to-r from-slate-800/30 to-blue-800/30">
        <h4 className="font-semibold">Interactive Drill Suggestion</h4>
        <p className="text-slate-300">Choose a drill and set a goal — try to beat your time or increase accuracy each session.</p>
      </div>
    </div>
  );
}

function PositionCard({ pos, drills }) {
  return (
    <div className="p-3 rounded bg-slate-800/30">
      <div className="flex items-center justify-between">
        <div>
          <div className="font-semibold">{pos}</div>
          <div className="text-sm text-slate-300">{drills.slice(0,2).join(' • ')}{drills.length>2 ? ' • ...' : ''}</div>
        </div>
        <div>
          <svg width="42" height="42" viewBox="0 0 24 24" fill="none">
            <circle cx="12" cy="12" r="10" stroke="#00e0ff" strokeWidth="1" />
            <text x="50%" y="52%" textAnchor="middle" alignmentBaseline="middle" fontSize="10" fill="#00e0ff">{pos[0]}</text>
          </svg>
        </div>
      </div>
    </div>
  );
}

function LogForm({ onAdd }) {
  const [date, setDate] = useState(new Date().toISOString().slice(0,10));
  const [hours, setHours] = useState('1');
  const [drill, setDrill] = useState(GENERAL_DRILLS[0]);
  const [position, setPosition] = useState(POSITIONS[1]);
  const [notes, setNotes] = useState('');
  const [msg, setMsg] = useState('');

  const submit = () => {
    const h = parseFloat(hours);
    if (!h || h <= 0) { setMsg('Enter valid hours'); return; }
    onAdd({ date, hours: h, drill, position, notes });
    setMsg('Saved practice log ✅');
    setTimeout(() => setMsg(''), 2000);
  };

  return (
    <div className="space-y-2">
      <div className="grid grid-cols-2 gap-2">
        <input type="date" value={date} onChange={e=>setDate(e.target.value)} className="p-2 rounded bg-slate-800" />
        <input value={hours} onChange={e=>setHours(e.target.value)} className="p-2 rounded bg-slate-800" placeholder="Hours (e.g., 1.5)" />
      </div>
      <div className="grid grid-cols-2 gap-2">
        <select value={drill} onChange={e=>setDrill(e.target.value)} className="p-2 rounded bg-slate-800">
          {GENERAL_DRILLS.map(g=> <option key={g} value={g}>{g}</option>)}
        </select>
        <select value={position} onChange={e=>setPosition(e.target.value)} className="p-2 rounded bg-slate-800">
          {POSITIONS.map(p=> <option key={p} value={p}>{p}</option>)}
        </select>
      </div>
      <textarea value={notes} onChange={e=>setNotes(e.target.value)} className="w-full p-2 rounded bg-slate-800" placeholder="Notes / goals"></textarea>
      <div className="flex gap-2">
        <button className="px-4 py-2 rounded bg-gradient-to-r from-green-500 to-teal-500" onClick={submit}>Save Session</button>
        <button className="px-4 py-2 rounded bg-slate-700" onClick={()=>{ setDate(new Date().toISOString().slice(0,10)); setHours('1'); setNotes(''); }}>Reset</button>
      </div>
      {msg && <div className="text-green-300">{msg}</div>}
    </div>
  );
}

function SessionHistory({ logs }) {
  if (!logs || logs.length === 0) return <div className="text-slate-300">No sessions yet — log a practice to get started.</div>;
  const sorted = [...logs].sort((a,b)=> new Date(b.date) - new Date(a.date));
  const total = logs.reduce((s, l) => s + (parseFloat(l.hours)||0), 0);
  return (
    <div>
      <div className="text-slate-300 mb-2">Total hours: <strong>{total.toFixed(2)}</strong></div>
      <div className="space-y-2">
        {sorted.map((l, i) => (
          <div key={i} className="p-2 rounded bg-slate-800/20 flex justify-between">
            <div>
              <div className="font-semibold">{l.drill} • {l.position}</div>
              <div className="text-sm text-slate-300">{l.notes}</div>
            </div>
            <div className="text-right text-sm">
              <div>{l.date}</div>
              <div className="font-semibold">{l.hours} h</div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

function Leaderboard({ users, highlightEmail }) {
  const rows = Object.entries(users).map(([email, u]) => {
    const total = (u.logs || []).reduce((s,l) => s + (parseFloat(l.hours)||0), 0);
    const drills = (u.logs || []).reduce((acc,l)=> { acc[l.drill] = (acc[l.drill]||0)+1; return acc; }, {});
    return { email, name: u.name, total, drills };
  }).sort((a,b)=> b.total - a.total);

  return (
    <div className="space-y-2">
      {rows.length===0 && <div className="text-slate-300">No data yet</div>}
      {rows.map((r, idx) => (
        <div key={r.email} className={`p-2 rounded flex justify-between items-center ${r.email===highlightEmail ? 'bg-gradient-to-r from-yellow-500/20 to-transparent' : 'bg-slate-800/10'}`}>
          <div>
            <div className="font-semibold">{idx+1}. {r.name}</div>
            <div className="text-sm text-slate-300">{r.email}</div>
          </div>
          <div className="text-right">
            <div className="font-bold">{r.total.toFixed(1)} h</div>
            <div className="text-xs text-slate-300">Top drills: {Object.keys(r.drills).slice(0,2).join(', ') || '—'}</div>
          </div>
        </div>
      ))}
    </div>
  );
}
