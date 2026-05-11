import React, { useState, useEffect, useMemo, useRef } from 'react';
import { initializeApp } from 'firebase/app';
import { 
  getAuth, 
  signInWithCustomToken, 
  signInAnonymously, 
  onAuthStateChanged, 
  GoogleAuthProvider, 
  signInWithPopup, 
  signOut 
} from 'firebase/auth';
import { 
  getFirestore, 
  doc, 
  setDoc, 
  onSnapshot, 
  collection, 
  query, 
  where 
} from 'firebase/firestore';
import { 
  Users, 
  Plus, 
  Trash2, 
  ArrowLeft, 
  UploadCloud, 
  X, 
  CheckSquare, 
  Settings, 
  LogOut, 
  Cloud, 
  CloudOff,
  User
} from 'lucide-react';
import * as XLSX from 'xlsx';

// --- Firebase 配置 (請在此填入您的 Firebase 配置) ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'moral-system-pro';

const CATEGORIES = {
  positive: ['遵守秩序', '課業優良', '值日盡責', '整齊清潔', '服儀端正', '禮節週到', '熱心公務', '其他獎勵'],
  negative: ['秩序欠佳', '欠繳作業', '工作怠惰', '環境髒亂', '缺乏責任感', '言行不當', '遲到', '其他處罰']
};

export default function App() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [currentView, setCurrentView] = useState('dashboard');
  const [appData, setAppData] = useState({ classes: [], students: [], records: [] });
  const [selectedClass, setSelectedClass] = useState(null);
  const [notification, setNotification] = useState(null);

  // 1. 初始化身分驗證 (Rule 3)
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          // 預設先匿名登入，讓使用者可以先用，之後再選擇是否綁定 Google
          await signInAnonymously(auth);
        }
      } catch (error) {
        console.error("Auth initialization failed", error);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, (u) => {
      setUser(u);
      setLoading(false);
    });
    return () => unsubscribe();
  }, []);

  // 2. 監聽 Firestore 資料 (Rule 1 & 2)
  useEffect(() => {
    if (!user) return;

    // 建立私有資料路徑：/artifacts/{appId}/users/{userId}/{collectionName}
    const classRef = collection(db, 'artifacts', appId, 'users', user.uid, 'classes');
    const studentRef = collection(db, 'artifacts', appId, 'users', user.uid, 'students');
    const recordRef = collection(db, 'artifacts', appId, 'users', user.uid, 'records');

    const unsubClasses = onSnapshot(classRef, (snapshot) => {
      const classes = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setAppData(prev => ({ ...prev, classes }));
    }, (err) => console.error("Class listener error:", err));

    const unsubStudents = onSnapshot(studentRef, (snapshot) => {
      const students = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setAppData(prev => ({ ...prev, students }));
    }, (err) => console.error("Student listener error:", err));

    const unsubRecords = onSnapshot(recordRef, (snapshot) => {
      const records = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setAppData(prev => ({ ...prev, records }));
    }, (err) => console.error("Record listener error:", err));

    return () => {
      unsubClasses();
      unsubStudents();
      unsubRecords();
    };
  }, [user]);

  // 操作函式：寫入 Firestore
  const upsertData = async (type, id, data) => {
    if (!user) return;
    const docRef = doc(db, 'artifacts', appId, 'users', user.uid, type, id);
    await setDoc(docRef, data, { merge: true });
  };

  const deleteData = async (type, id) => {
    if (!user) return;
    // Firestore 刪除通常使用 deleteDoc，但為了簡單，我們可以用 setDoc 標記刪除或直接覆蓋
    // 這裡示範直接透過系統刪除 (需注意：Firebase 權限規則要允許)
  };

  const loginWithGoogle = async () => {
    const provider = new GoogleAuthProvider();
    try {
      await signInWithPopup(auth, provider);
      showNotify("Google 登入成功，資料已同步");
    } catch (e) {
      showNotify("登入失敗: " + e.message);
    }
  };

  const showNotify = (msg) => {
    setNotification(msg);
    setTimeout(() => setNotification(null), 3000);
  };

  if (loading) return <div className="flex items-center justify-center h-screen font-bold">載入中...</div>;

  return (
    <div className="min-h-screen bg-gray-50 pb-24 font-sans text-gray-900 select-none">
      {/* Header */}
      <header className="bg-white/80 backdrop-blur-md border-b sticky top-0 z-40 h-16 flex items-center justify-between px-6 shadow-sm">
        <div className="flex items-center gap-3 text-indigo-600 font-black text-xl" onClick={() => setCurrentView('dashboard')}>
          <div className="bg-indigo-100 p-2 rounded-xl"><Users size={24} /></div>
          <span className="hidden sm:inline">品德管理系統</span>
        </div>
        
        <div className="flex items-center gap-3">
          {user?.isAnonymous ? (
            <button onClick={loginWithGoogle} className="flex items-center gap-2 bg-indigo-600 text-white px-4 py-2 rounded-full text-sm font-bold shadow-lg shadow-indigo-200">
              <Cloud size={18} /> <span>登入同步</span>
            </button>
          ) : (
            <div className="flex items-center gap-2 text-sm font-bold text-gray-500">
              <div className="w-8 h-8 rounded-full bg-green-100 text-green-600 flex items-center justify-center">
                <User size={16} />
              </div>
              <button onClick={() => signOut(auth)}><LogOut size={18} /></button>
            </div>
          )}
        </div>
      </header>

      {/* Notification */}
      {notification && (
        <div className="fixed top-20 left-1/2 -translate-x-1/2 bg-gray-900 text-white px-8 py-3 rounded-2xl z-50 text-sm font-bold shadow-2xl animate-bounce">
          {notification}
        </div>
      )}

      <main className="p-4 max-w-4xl mx-auto">
        {currentView === 'dashboard' && (
          <div className="space-y-6">
            <div className="flex justify-between items-end">
              <div>
                <h1 className="text-3xl font-black text-gray-800">班級清單</h1>
                <p className="text-gray-400 font-bold">目前管理 {appData.classes.length} 個班級</p>
              </div>
              <button onClick={() => setCurrentView('import')} className="bg-indigo-600 text-white p-4 rounded-2xl shadow-xl shadow-indigo-100 active:scale-90 transition">
                <Plus size={24} />
              </button>
            </div>

            <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
              {appData.classes.map(c => (
                <div key={c.id} onClick={() => { setSelectedClass(c); setCurrentView('manage'); }} className="bg-white p-6 rounded-3xl shadow-sm border border-gray-100 flex justify-between items-center active:bg-gray-50 transition cursor-pointer">
                  <div className="flex items-center gap-5">
                    <div className="w-14 h-14 bg-indigo-50 text-indigo-600 rounded-2xl flex items-center justify-center font-black text-2xl">{c.name[0]}</div>
                    <div>
                      <div className="font-black text-xl">{c.name}</div>
                      <div className="text-sm font-bold text-gray-400">{appData.students.filter(s => s.classId === c.id).length} 位學生</div>
                    </div>
                  </div>
                  <button onClick={(e) => { e.stopPropagation(); /* 這裡處理刪除邏輯 */ }} className="text-gray-200 hover:text-red-400 transition">
                    <Trash2 size={20} />
                  </button>
                </div>
              ))}
            </div>
          </div>
        )}

        {currentView === 'import' && (
          <ImportForm 
            onBack={() => setCurrentView('dashboard')} 
            onSave={async (name, stus) => {
              const cid = 'cls_' + Date.now();
              await upsertData('classes', cid, { id: cid, name });
              for (let s of stus) {
                const sid = 'std_' + Math.random().toString(36).substr(2, 9);
                await upsertData('students', sid, { ...s, id: sid, classId: cid });
              }
              setCurrentView('dashboard');
              showNotify("班級建立成功！");
            }}
          />
        )}

        {currentView === 'manage' && selectedClass && (
          <ClassManager 
            cls={selectedClass}
            students={appData.students.filter(s => s.classId === selectedClass.id)}
            records={appData.records.filter(r => r.classId === selectedClass.id)}
            onBack={() => setCurrentView('dashboard')}
            onAddRecords={async (recs) => {
              for (let r of recs) {
                const rid = 'rec_' + Math.random().toString(36).substr(2, 9);
                await upsertData('records', rid, { ...r, id: rid });
              }
              showNotify("已儲存紀錄");
            }}
          />
        )}
      </main>
    </div>
  );
}

function ImportForm({ onBack, onSave }) {
  const [name, setName] = useState('');
  const [file, setFile] = useState(null);
  const inputRef = useRef();

  const handleFile = (e) => {
    const f = e.target.files[0];
    if (f) setFile(f);
  };

  const process = () => {
    if (!name || !file) return alert("請填寫班級名稱並上傳名單");
    const reader = new FileReader();
    reader.onload = (e) => {
      const data = new Uint8Array(e.target.result);
      const wb = XLSX.read(data, { type: 'array' });
      const json = XLSX.utils.sheet_to_json(wb.Sheets[wb.SheetNames[0]], { header: 1 });
      const headers = json[0];
      const sIdx = headers.indexOf('座號');
      const nIdx = headers.indexOf('姓名');
      const students = json.slice(1).filter(r => r[nIdx]).map(r => ({
        seatNo: r[sIdx],
        name: r[nIdx]
      }));
      onSave(name, students);
    };
    reader.readAsArrayBuffer(file);
  };

  return (
    <div className="space-y-6">
      <button onClick={onBack} className="flex items-center gap-2 font-black text-gray-500"><ArrowLeft /> 返回</button>
      <div className="bg-white p-8 rounded-[2rem] shadow-xl shadow-indigo-100/50 space-y-8">
        <div>
          <label className="block text-sm font-black text-gray-400 mb-2 uppercase tracking-widest">班級名稱</label>
          <input type="text" value={name} onChange={e => setName(e.target.value)} className="w-full p-5 bg-gray-50 rounded-2xl outline-none font-black text-xl focus:ring-4 ring-indigo-50 transition" placeholder="例如：101" />
        </div>
        <div onClick={() => inputRef.current.click()} className="border-4 border-dashed border-gray-100 p-12 rounded-[2rem] text-center bg-gray-50/50 cursor-pointer hover:bg-gray-50 transition">
          <input type="file" ref={inputRef} onChange={handleFile} className="hidden" accept=".xlsx,.csv" />
          <div className="bg-white w-16 h-16 rounded-2xl shadow-md mx-auto flex items-center justify-center text-indigo-500 mb-4"><UploadCloud size={32} /></div>
          <p className="font-black text-lg text-gray-500">{file ? file.name : "上傳學生名單 Excel"}</p>
          <p className="text-xs font-bold text-gray-300 mt-2">需包含「座號」與「姓名」欄位</p>
        </div>
        <button onClick={process} className="w-full py-5 bg-indigo-600 text-white rounded-2xl font-black text-xl shadow-xl shadow-indigo-200">建立班級</button>
      </div>
    </div>
  );
}

function ClassManager({ cls, students, records, onBack, onAddRecords }) {
  const [search, setSearch] = useState('');
  const [isMulti, setIsMulti] = useState(false);
  const [selectedIds, setSelectedIds] = useState(new Set());
  const [activeStudent, setActiveStudent] = useState(null);

  const list = useMemo(() => {
    return students.map(s => {
      const rs = records.filter(r => r.studentId === s.id);
      const pos = rs.filter(r => r.points > 0).reduce((a, b) => a + b.points, 0);
      const neg = rs.filter(r => r.points < 0).reduce((a, b) => a + b.points, 0);
      return { ...s, pos, neg };
    }).filter(s => s.name.includes(search) || s.seatNo?.toString().includes(search));
  }, [students, records, search]);

  const toggleSelect = (id) => {
    const next = new Set(selectedIds);
    if (next.has(id)) next.delete(id); else next.add(id);
    setSelectedIds(next);
  };

  return (
    <div className="space-y-4">
      <div className="sticky top-16 bg-gray-50/90 backdrop-blur-md pt-2 pb-4 z-30">
        <div className="flex justify-between items-center mb-4">
          <button onClick={onBack} className="flex items-center gap-2 font-black text-gray-500"><ArrowLeft size={20}/> {cls.name}</button>
          <button onClick={() => { setIsMulti(!isMulti); setSelectedIds(new Set()); }} className={`p-3 rounded-2xl font-black transition shadow-sm ${isMulti ? 'bg-indigo-600 text-white' : 'bg-white text-gray-400'}`}>
            <CheckSquare size={20} />
          </button>
        </div>
        <div className="relative">
          <input type="text" placeholder="快速搜尋..." value={search} onChange={e => setSearch(e.target.value)} className="w-full p-4 pl-12 bg-white rounded-2xl shadow-sm outline-none font-bold" />
          <div className="absolute left-4 top-1/2 -translate-y-1/2 text-gray-300 font-bold"><Users size={20} /></div>
        </div>
      </div>

      <div className="grid grid-cols-2 sm:grid-cols-3 gap-3">
        {list.map(s => (
          <div key={s.id} onClick={() => isMulti ? toggleSelect(s.id) : setActiveStudent(s)} className={`relative bg-white p-5 rounded-[2rem] border-4 transition active:scale-95 ${selectedIds.has(s.id) ? 'border-indigo-500 bg-indigo-50' : 'border-transparent shadow-sm'}`}>
            <div className="absolute top-4 left-4 w-8 h-8 bg-gray-50 rounded-xl flex items-center justify-center text-[10px] font-black text-gray-400">{s.seatNo}</div>
            <div className="text-center mt-6">
              <div className="font-black text-xl mb-3">{s.name}</div>
              <div className="flex gap-2">
                <div className="flex-1 bg-green-50 text-green-600 py-1 rounded-xl text-[10px] font-black">+{s.pos}</div>
                <div className="flex-1 bg-red-50 text-red-600 py-1 rounded-xl text-[10px] font-black">{s.neg}</div>
              </div>
            </div>
          </div>
        ))}
      </div>

      {isMulti && (
        <div className="fixed bottom-8 left-4 right-4 bg-gray-900 text-white p-5 rounded-[2.5rem] shadow-2xl flex justify-between items-center z-50">
          <span className="font-black ml-2">已選擇 {selectedIds.size} 人</span>
          <div className="flex gap-2">
            <button onClick={() => setIsMulti(false)} className="px-5 py-3 font-bold text-gray-400">取消</button>
            <button onClick={() => setActiveStudent('multi')} disabled={selectedIds.size === 0} className="bg-indigo-500 px-8 py-3 rounded-2xl font-black disabled:opacity-50">批量給分</button>
          </div>
        </div>
      )}

      {activeStudent && (
        <RecordModal 
          target={activeStudent === 'multi' ? `已選 ${selectedIds.size} 位學生` : activeStudent.name}
          onClose={() => { setActiveStudent(null); setIsMulti(false); }}
          onSave={(data) => {
            const targets = activeStudent === 'multi' ? students.filter(s => selectedIds.has(s.id)) : [activeStudent];
            const newRecs = targets.map(s => ({
              ...data,
              studentId: s.id,
              studentName: s.name,
              classId: cls.id,
              date: new Date().toISOString()
            }));
            onAddRecords(newRecs);
            setActiveStudent(null);
            setIsMulti(false);
          }}
        />
      )}
    </div>
  );
}

function RecordModal({ target, onClose, onSave }) {
  const [type, setType] = useState('positive');
  const [item, setItem] = useState('');
  const [pts, setPts] = useState(1);

  return (
    <div className="fixed inset-0 bg-gray-900/60 backdrop-blur-sm z-50 flex items-end justify-center p-4">
      <div className="bg-white w-full max-w-lg rounded-[3rem] p-8 pb-10 shadow-2xl animate-in slide-in-from-bottom-20">
        <div className="flex justify-between items-center mb-8">
          <div>
            <div className="text-xs font-black text-gray-300 uppercase tracking-widest mb-1">正在紀錄</div>
            <h3 className="text-2xl font-black text-indigo-600">{target}</h3>
          </div>
          <button onClick={onClose} className="bg-gray-50 p-3 rounded-2xl text-gray-400"><X /></button>
        </div>

        <div className="flex bg-gray-100 p-2 rounded-2xl mb-8">
          <button onClick={() => { setType('positive'); setItem(''); }} className={`flex-1 py-4 rounded-xl font-black transition ${type === 'positive' ? 'bg-white text-green-600 shadow-sm' : 'text-gray-400'}`}>優點獎勵</button>
          <button onClick={() => { setType('negative'); setItem(''); }} className={`flex-1 py-4 rounded-xl font-black transition ${type === 'negative' ? 'bg-white text-red-600 shadow-sm' : 'text-gray-400'}`}>缺點處置</button>
        </div>

        <div className="grid grid-cols-2 sm:grid-cols-4 gap-2 mb-8 max-h-48 overflow-y-auto no-scrollbar">
          {CATEGORIES[type].map(i => (
            <button key={i} onClick={() => setItem(i)} className={`py-3 px-2 text-[10px] font-black rounded-xl border-2 transition ${item === i ? (type === 'positive' ? 'bg-green-50 border-green-500 text-green-700' : 'bg-red-50 border-red-500 text-red-700') : 'bg-white border-gray-50 text-gray-500'}`}>{i}</button>
          ))}
        </div>

        <div className="flex items-center justify-between bg-gray-50 p-5 rounded-3xl mb-8">
          <span className="font-black text-gray-500">異動點數</span>
          <div className="flex items-center gap-6">
            <button onClick={() => setPts(Math.max(1, pts-1))} className="w-12 h-12 bg-white rounded-2xl shadow-sm flex items-center justify-center font-black text-xl">-</button>
            <span className="text-3xl font-black text-indigo-600 w-8 text-center">{pts}</span>
            <button onClick={() => setPts(pts+1)} className="w-12 h-12 bg-white rounded-2xl shadow-sm flex items-center justify-center font-black text-xl">+</button>
          </div>
        </div>

        <button onClick={() => onSave({ type, item, points: type === 'positive' ? pts : -pts })} disabled={!item} className={`w-full py-5 rounded-[2rem] font-black text-xl text-white shadow-2xl transition ${!item ? 'bg-gray-200' : (type === 'positive' ? 'bg-green-600 shadow-green-200' : 'bg-red-600 shadow-red-200')}`}>
          確認提交
        </button>
      </div>
    </div>
  );
}