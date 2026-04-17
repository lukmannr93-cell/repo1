# repo1
aplikasi digital loan
import React, { useState, useEffect, useMemo } from 'react';
import { 
  LayoutDashboard, 
  FileText, 
  Users, 
  LogOut, 
  PlusCircle, 
  Download, 
  Search, 
  CheckCircle2, 
  Clock, 
  XCircle,
  Key,
  Mail,
  User,
  ArrowLeft,
  Calculator,
  ChevronRight,
  ShieldCheck,
  UserCheck,
  Percent
} from 'lucide-react';

// --- Utils ---
const formatCurrency = (amount) => {
  return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR' }).format(amount);
};

const numberToWords = (num) => {
  const units = ['', 'Satu', 'Dua', 'Tiga', 'Empat', 'Lima', 'Enam', 'Tujuh', 'Delapan', 'Sembilan', 'Sepuluh', 'Sebelas'];
  if (num < 12) return units[num];
  if (num < 20) return numberToWords(num - 10) + ' Belas';
  if (num < 100) return numberToWords(Math.floor(num / 10)) + ' Puluh ' + numberToWords(num % 10);
  if (num < 200) return 'Seratus ' + numberToWords(num - 100);
  if (num < 1000) return numberToWords(Math.floor(num / 100)) + ' Ratus ' + numberToWords(num % 100);
  if (num < 2000) return 'Seribu ' + numberToWords(num - 1000);
  if (num < 1000000) return numberToWords(Math.floor(num / 1000)) + ' Ribu ' + numberToWords(num % 1000);
  if (num < 1000000000) return numberToWords(Math.floor(num / 1000000)) + ' Juta ' + numberToWords(num % 1000000);
  return "Angka terlalu besar";
};

// Kalkulasi Cicilan dengan Bunga 1% Flat per Bulan
const calculateInstallment = (principal, months) => {
  if (!principal || !months) return { total: 0, base: 0, interest: 0 };
  const base = principal / months;
  const interest = principal * 0.01; // Bunga 1% dari pokok
  return {
    total: base + interest,
    base: base,
    interest: interest
  };
};

// --- Daftar Departemen Lengkap ---
const DEPARTMENTS = [
  "TOTAL QUALITY ASSURANCE",
  "HRGA",
  "MECANICAL & ENGINERING",
  "PRODUKSI",
  "WAREHOUSE FINISH GOOD",
  "CENTRAL WAREHOUSE",
  "FINANCE",
  "ESR",
  "PPWIP",
  "WSU",
  "CSP"
];

// --- Mock Data ---
const INITIAL_LOANS = [
  {
    id: 'KPR-001',
    nama: 'Budi Santoso',
    noAnggota: 'M-123',
    nik: '3201234567890001',
    noRek: '789012345',
    jabatan: 'Operator Produksi',
    departemen: 'PRODUKSI',
    tujuan: 'Biaya Sekolah',
    jumlah: 5000000,
    tenor: 12,
    status: 'Pending',
    tglPengajuan: '15/05/2025',
    jenisKelamin: 'Pria',
    jenisPermohonan: 'Baru',
    approvals: { hod: false, hrga: false, ketua: false }
  },
  {
    id: 'KPR-002',
    nama: 'Siti Aminah',
    noAnggota: 'M-124',
    nik: '3201234567890002',
    noRek: '789012346',
    jabatan: 'Admin HR',
    departemen: 'HRGA',
    tujuan: 'Renovasi Rumah',
    jumlah: 15000000,
    tenor: 24,
    status: 'Approved',
    tglPengajuan: '10/05/2025',
    jenisKelamin: 'Wanita',
    jenisPermohonan: 'Penambahan',
    approvals: { hod: true, hrga: true, ketua: true }
  }
];

export default function App() {
  const [view, setView] = useState('login'); 
  const [user, setUser] = useState(null);
  const [loans, setLoans] = useState(INITIAL_LOANS);
  const [searchTerm, setSearchTerm] = useState('');

  // --- Auth Handlers ---
  const handleLogin = (e) => {
    e.preventDefault();
    const email = e.target.email.value;
    const role = email.includes('admin') ? 'admin' : 'user';
    setUser({ email, role, name: role === 'admin' ? 'Administrator' : 'Karyawan User' });
    setView(role === 'admin' ? 'admin-dash' : 'user-dash');
  };

  const handleLogout = () => {
    setUser(null);
    setView('login');
  };

  const handleResetPassword = (e) => {
    e.preventDefault();
    alert('Link reset password telah dikirim ke email Anda.');
    setView('login');
  };

  const addLoan = (newLoan) => {
    setLoans([newLoan, ...loans]);
    setView('user-dash');
  };

  const updateLoan = (updatedLoan) => {
    setLoans(loans.map(l => l.id === updatedLoan.id ? updatedLoan : l));
  };

  // --- Improved XLS Export Function (HTML Table Method for Excel compatibility) ---
  const exportToExcel = () => {
    const tableHeaders = [
      "No Permohonan", "Tanggal", "Nama", "No Anggota", "NIK", "No Rekening", 
      "Departemen", "Jabatan", "Tujuan", "Jumlah Pokok", "Tenor (Bulan)", 
      "Bunga 1%/Bln", "Total Cicilan/Bln", "Status Akhir", "ACC HOD", "ACC HRGA", "ACC Ketua"
    ];

    const rows = loans.map(l => {
      const calc = calculateInstallment(l.jumlah, l.tenor);
      return `
        <tr>
          <td>${l.id}</td>
          <td>${l.tglPengajuan}</td>
          <td>${l.nama}</td>
          <td>${l.noAnggota}</td>
          <td>'${l.nik}</td> 
          <td>'${l.noRek}</td>
          <td>${l.departemen}</td>
          <td>${l.jabatan}</td>
          <td>${l.tujuan}</td>
          <td>${l.jumlah}</td>
          <td>${l.tenor}</td>
          <td>${calc.interest}</td>
          <td>${calc.total}</td>
          <td>${l.status}</td>
          <td>${l.approvals?.hod ? 'DISETUJUI' : '-'}</td>
          <td>${l.approvals?.hrga ? 'DISETUJUI' : '-'}</td>
          <td>${l.approvals?.ketua ? 'DISETUJUI' : '-'}</td>
        </tr>
      `;
    }).join("");

    const htmlTemplate = `
      <html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
      <head>
        <meta charset="utf-8">
        <!--[if gte mso 9]><xml><x:ExcelWorkbook><x:ExcelWorksheets><x:ExcelWorksheet><x:Name>Data Pengajuan Kredit</x:Name><x:WorksheetOptions><x:DisplayGridlines/></x:WorksheetOptions></x:ExcelWorksheet></x:ExcelWorksheets></x:ExcelWorkbook></xml><![endif]-->
        <style>
          table { border-collapse: collapse; }
          th { background-color: #065f46; color: white; border: 1px solid #ccc; padding: 5px; }
          td { border: 1px solid #ccc; padding: 5px; }
        </style>
      </head>
      <body>
        <h3>DATA PENGAJUAN KREDIT KOPERASI MENDIS MANDIRI</h3>
        <table>
          <thead>
            <tr>${tableHeaders.map(h => `<th>${h}</th>`).join("")}</tr>
          </thead>
          <tbody>
            ${rows}
          </tbody>
        </table>
      </body>
      </html>
    `;

    const blob = new Blob([htmlTemplate], { type: 'application/vnd.ms-excel' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = url;
    link.download = `Laporan_Kredit_Mendis_Mandiri_${new Date().getTime()}.xls`;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    URL.revokeObjectURL(url);
  };

  if (view === 'login') return <LoginView setView={setView} handleLogin={handleLogin} />;
  if (view === 'reset-password') return <ResetPasswordView setView={setView} handleResetPassword={handleResetPassword} />;

  return (
    <div className="min-h-screen bg-slate-50 flex">
      {/* Sidebar */}
      <aside className="w-64 bg-emerald-900 text-white hidden md:flex flex-col border-r border-emerald-800">
        <div className="p-8 text-center md:text-left">
          <h1 className="text-xl font-black tracking-tight text-emerald-50">MENDIS MANDIRI</h1>
          <p className="text-[10px] text-emerald-400 font-bold uppercase tracking-widest mt-1 opacity-75">Sistem Kredit Koperasi</p>
        </div>
        
        <nav className="flex-1 px-4 space-y-2">
          {user?.role === 'admin' ? (
            <button 
              onClick={() => setView('admin-dash')}
              className={`flex items-center w-full p-3 rounded-xl transition ${view === 'admin-dash' ? 'bg-emerald-800 shadow-lg text-white' : 'text-emerald-300 hover:bg-emerald-800/50'}`}
            >
              <LayoutDashboard className="mr-3 w-5 h-5" /> Dashboard Admin
            </button>
          ) : (
            <>
              <button 
                onClick={() => setView('user-dash')}
                className={`flex items-center w-full p-3 rounded-xl transition ${view === 'user-dash' ? 'bg-emerald-800 shadow-lg text-white' : 'text-emerald-300 hover:bg-emerald-800/50'}`}
              >
                <LayoutDashboard className="mr-3 w-5 h-5" /> Dashboard Saya
              </button>
              <button 
                onClick={() => setView('form')}
                className={`flex items-center w-full p-3 rounded-xl transition ${view === 'form' ? 'bg-emerald-800 shadow-lg text-white' : 'text-emerald-300 hover:bg-emerald-800/50'}`}
              >
                <PlusCircle className="mr-3 w-5 h-5" /> Pengajuan Baru
              </button>
            </>
          )}
        </nav>

        <div className="p-6 border-t border-emerald-800">
          <div className="flex items-center mb-6 px-2">
            <div className="w-10 h-10 rounded-xl bg-emerald-700 text-emerald-50 flex items-center justify-center font-bold shadow-inner">
              {user?.name.charAt(0)}
            </div>
            <div className="ml-3 overflow-hidden">
              <p className="text-sm font-bold truncate text-emerald-50">{user?.name}</p>
              <p className="text-[10px] text-emerald-400 uppercase font-bold">{user?.role}</p>
            </div>
          </div>
          <button 
            onClick={handleLogout}
            className="flex items-center w-full p-3 text-sm text-emerald-300 hover:text-white hover:bg-red-900/30 rounded-xl transition"
          >
            <LogOut className="mr-2 w-4 h-4" /> Keluar
          </button>
        </div>
      </aside>

      {/* Main Content */}
      <main className="flex-1 overflow-y-auto p-4 md:p-10">
        {view === 'admin-dash' && <AdminDashboard loans={loans} setLoans={setLoans} searchTerm={searchTerm} setSearchTerm={setSearchTerm} exportToExcel={exportToExcel} updateLoan={updateLoan} />}
        {view === 'user-dash' && <UserDashboard loans={loans} setView={setView} user={user} />}
        {view === 'form' && <LoanForm onSubmit={addLoan} onCancel={() => setView('user-dash')} />}
      </main>
    </div>
  );
}

// --- VIEWS ---

function LoginView({ setView, handleLogin }) {
  return (
    <div className="min-h-screen bg-emerald-950 flex items-center justify-center p-4">
      <div className="max-w-md w-full bg-white rounded-3xl shadow-2xl p-10 relative overflow-hidden">
        <div className="absolute top-0 right-0 w-32 h-32 bg-emerald-50 rounded-full -mr-16 -mt-16 z-0"></div>
        <div className="relative z-10 text-center">
          <div className="w-16 h-16 bg-emerald-800 rounded-2xl mx-auto flex items-center justify-center mb-4 shadow-xl shadow-emerald-200">
            <ShieldCheck className="text-white w-10 h-10" />
          </div>
          <h2 className="text-3xl font-black text-slate-800">Mendis Mandiri</h2>
          <p className="text-slate-500 mt-2 font-medium italic">Koperasi Karyawan Digital</p>
          
          <form onSubmit={handleLogin} className="mt-10 space-y-6 text-left">
            <div>
              <label className="block text-xs font-black text-slate-400 uppercase tracking-widest mb-2">ID Perusahaan / Email</label>
              <div className="relative">
                <Mail className="absolute left-4 top-3.5 w-5 h-5 text-slate-400" />
                <input name="email" type="email" required placeholder="name@company.id" className="w-full pl-12 pr-4 py-3.5 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-4 focus:ring-emerald-100 focus:border-emerald-500 transition outline-none" />
              </div>
            </div>
            
            <div>
              <label className="block text-xs font-black text-slate-400 uppercase tracking-widest mb-2">Kata Sandi</label>
              <div className="relative">
                <Key className="absolute left-4 top-3.5 w-5 h-5 text-slate-400" />
                <input type="password" required placeholder="••••••••" className="w-full pl-12 pr-4 py-3.5 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-4 focus:ring-emerald-100 focus:border-emerald-500 transition outline-none" />
              </div>
            </div>

            <button type="submit" className="w-full bg-emerald-800 text-white font-black py-4 px-4 rounded-2xl hover:bg-emerald-900 shadow-xl shadow-emerald-800/20 transform active:scale-[0.98] transition-all uppercase tracking-widest">
              Masuk
            </button>
            <p className="text-center text-xs text-slate-400">Gunakan 'admin@kopkar.id' untuk akses admin</p>
          </form>
        </div>
      </div>
    </div>
  );
}

function ResetPasswordView({ setView, handleResetPassword }) {
  return (
    <div className="min-h-screen bg-slate-50 flex items-center justify-center p-4">
      <div className="max-w-md w-full bg-white rounded-3xl shadow-xl p-10 border border-slate-100">
        <button onClick={() => setView('login')} className="flex items-center text-slate-400 hover:text-emerald-700 mb-8 font-bold text-sm transition">
          <ArrowLeft className="w-4 h-4 mr-2" /> Kembali ke Login
        </button>
        <h2 className="text-2xl font-black text-slate-800 mb-2">Lupa Password?</h2>
        <p className="text-slate-500 mb-8 leading-relaxed">Masukkan email terdaftar. Kami akan mengirimkan instruksi pemulihan ke inbox Anda.</p>
        
        <form onSubmit={handleResetPassword} className="space-y-6">
          <input type="email" required placeholder="nama@email.com" className="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-4 focus:ring-emerald-100 focus:border-emerald-500 outline-none transition" />
          <button type="submit" className="w-full bg-emerald-800 text-white font-black py-4 px-4 rounded-2xl hover:bg-emerald-900 shadow-xl shadow-emerald-800/20 transition transform active:scale-95 uppercase tracking-widest">
            Kirim Link
          </button>
        </form>
      </div>
    </div>
  );
}

function AdminDashboard({ loans, setLoans, searchTerm, setSearchTerm, exportToExcel, updateLoan }) {
  const [selectedLoan, setSelectedLoan] = useState(null);

  const filteredLoans = loans.filter(l => 
    l.nama.toLowerCase().includes(searchTerm.toLowerCase()) || 
    l.id.toLowerCase().includes(searchTerm.toLowerCase())
  );

  const handleProcessApproval = (loan, type) => {
    const newApprovals = { ...loan.approvals, [type]: !loan.approvals[type] };
    
    let newStatus = loan.status;
    if (newApprovals.hod && newApprovals.hrga && newApprovals.ketua) {
      newStatus = 'Approved';
    } else if (newStatus === 'Approved') {
      newStatus = 'Pending';
    }

    const updated = { ...loan, approvals: newApprovals, status: newStatus };
    updateLoan(updated);
    setSelectedLoan(updated);
  };

  return (
    <div className="space-y-8 animate-in fade-in duration-500">
      <div className="flex flex-col md:flex-row md:items-center justify-between gap-6">
        <div>
          <h2 className="text-3xl font-black text-slate-800">Monitoring Kredit</h2>
          <p className="text-slate-500 font-medium">Review & persetujuan berjenjang (HOD, HRGA, Ketua)</p>
        </div>
        <button onClick={exportToExcel} className="flex items-center justify-center bg-white border-2 border-slate-200 text-slate-700 font-black py-3 px-6 rounded-2xl hover:bg-slate-50 hover:border-emerald-300 transition-all shadow-sm">
          <Download className="w-5 h-5 mr-3 text-emerald-600" /> EXPORT EXCEL (.XLS)
        </button>
      </div>

      <div className="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden">
        <div className="p-6 border-b border-slate-100 bg-slate-50/30">
          <div className="relative max-w-md">
            <Search className="absolute left-4 top-3.5 w-5 h-5 text-slate-400" />
            <input 
              type="text" 
              placeholder="Cari ID pengajuan atau nama karyawan..."
              className="w-full pl-12 pr-4 py-3 bg-white border border-slate-200 rounded-2xl text-sm focus:ring-4 focus:ring-emerald-100 outline-none transition font-bold"
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
            />
          </div>
        </div>

        <div className="overflow-x-auto">
          <table className="w-full text-left">
            <thead className="bg-slate-50 text-slate-400 text-[10px] font-black uppercase tracking-widest border-b border-slate-100">
              <tr>
                <th className="px-8 py-5">ID / Tanggal</th>
                <th className="px-8 py-5">Pemohon</th>
                <th className="px-8 py-5 text-right">Nominal + Bunga</th>
                <th className="px-8 py-5 text-center">Alur Approval</th>
                <th className="px-8 py-5">Status Akhir</th>
                <th className="px-8 py-5 text-center">Tindakan</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {filteredLoans.map((loan) => {
                const calc = calculateInstallment(loan.jumlah, loan.tenor);
                return (
                  <tr key={loan.id} className="hover:bg-emerald-50/30 transition-colors">
                    <td className="px-8 py-6">
                      <div className="text-sm font-black text-slate-800">{loan.id}</div>
                      <div className="text-xs font-bold text-slate-400">{loan.tglPengajuan}</div>
                    </td>
                    <td className="px-8 py-6">
                      <div className="text-sm font-black text-slate-800">{loan.nama}</div>
                      <div className="text-xs font-bold text-slate-400 uppercase tracking-tighter">{loan.departemen} • {loan.jabatan}</div>
                    </td>
                    <td className="px-8 py-6 text-right">
                      <div className="text-sm font-black text-emerald-800">{formatCurrency(loan.jumlah)}</div>
                      <div className="text-[10px] font-bold text-slate-400 italic">Cicilan: {formatCurrency(calc.total)}/bln</div>
                    </td>
                    <td className="px-8 py-6">
                      <div className="flex items-center justify-center space-x-2">
                        <div className={`w-3 h-3 rounded-full ${loan.approvals?.hod ? 'bg-emerald-500 shadow-lg shadow-emerald-200' : 'bg-slate-200'}`} title="HOD Approved"></div>
                        <div className="w-4 h-0.5 bg-slate-100"></div>
                        <div className={`w-3 h-3 rounded-full ${loan.approvals?.hrga ? 'bg-emerald-500 shadow-lg shadow-emerald-200' : 'bg-slate-200'}`} title="HRGA Verified"></div>
                        <div className="w-4 h-0.5 bg-slate-100"></div>
                        <div className={`w-3 h-3 rounded-full ${loan.approvals?.ketua ? 'bg-emerald-500 shadow-lg shadow-emerald-200' : 'bg-slate-200'}`} title="Ketua Approved"></div>
                      </div>
                    </td>
                    <td className="px-8 py-6">
                      <span className={`px-3 py-1 rounded-full text-[10px] font-black uppercase tracking-widest ${
                        loan.status === 'Approved' ? 'bg-emerald-100 text-emerald-700' : 
                        loan.status === 'Rejected' ? 'bg-red-100 text-red-700' : 'bg-amber-100 text-amber-700'
                      }`}>
                        {loan.status}
                      </span>
                    </td>
                    <td className="px-8 py-6 text-center">
                      <button 
                        onClick={() => setSelectedLoan(loan)}
                        className="px-4 py-2 bg-emerald-800 text-white rounded-xl text-xs font-black hover:bg-emerald-900 transition shadow-lg shadow-emerald-800/10"
                      >
                        REVIEW & ACC
                      </button>
                    </td>
                  </tr>
                )
              })}
            </tbody>
          </table>
        </div>
      </div>

      {/* Review Modal */}
      {selectedLoan && (
        <div className="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
          <div className="bg-white rounded-3xl w-full max-w-2xl overflow-hidden shadow-2xl animate-in zoom-in-95 duration-200">
            <div className="bg-emerald-800 p-8 text-white flex justify-between items-center">
              <div>
                <h3 className="text-2xl font-black">Panel Review Approval</h3>
                <p className="text-emerald-300 text-sm italic font-medium">Data pengajuan digital {selectedLoan.id}</p>
              </div>
              <button onClick={() => setSelectedLoan(null)} className="p-2 hover:bg-emerald-700 rounded-xl transition text-white">
                <XCircle className="w-8 h-8" />
              </button>
            </div>
            
            <div className="p-8 space-y-8 text-sm">
              <div className="grid grid-cols-2 gap-8 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                <div>
                  <p className="text-[10px] font-black text-slate-400 uppercase tracking-widest mb-2">Informasi Pemohon</p>
                  <p className="font-black text-slate-800 text-base">{selectedLoan.nama}</p>
                  <p className="text-slate-500 font-bold">{selectedLoan.nik} • {selectedLoan.departemen}</p>
                  <p className="text-slate-400 text-xs mt-1">Rek: {selectedLoan.noRek}</p>
                </div>
                <div className="text-right">
                  <p className="text-[10px] font-black text-slate-400 uppercase tracking-widest mb-2">Rincian Kredit</p>
                  <p className="text-2xl font-black text-emerald-800">{formatCurrency(selectedLoan.jumlah)}</p>
                  <p className="text-slate-500 font-bold">Bunga 1%: {formatCurrency(selectedLoan.jumlah * 0.01)}</p>
                  <p className="text-emerald-600 text-xs font-bold mt-1">Total/Bln: {formatCurrency(calculateInstallment(selectedLoan.jumlah, selectedLoan.tenor).total)}</p>
                </div>
              </div>

              <div className="space-y-4">
                <p className="text-[10px] font-black text-slate-400 uppercase tracking-widest border-b border-slate-100 pb-2">Otorisasi Digital Admin</p>
                
                <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                  {[
                    { key: 'hod', label: 'HOD', icon: <User className="w-5 h-5" /> },
                    { key: 'hrga', label: 'HRGA Team', icon: <ShieldCheck className="w-5 h-5" /> },
                    { key: 'ketua', label: 'Ketua Koperasi', icon: <UserCheck className="w-5 h-5" /> }
                  ].map((item) => (
                    <div key={item.key} className={`p-4 rounded-2xl border-2 transition-all ${selectedLoan.approvals?.[item.key] ? 'border-emerald-500 bg-emerald-50' : 'border-slate-100 bg-slate-50'}`}>
                      <div className="flex items-center justify-between mb-4">
                        <div className={`p-2 rounded-lg ${selectedLoan.approvals?.[item.key] ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-200 text-slate-400'}`}>
                          {item.icon}
                        </div>
                        {selectedLoan.approvals?.[item.key] && <CheckCircle2 className="text-emerald-600 w-5 h-5" />}
                      </div>
                      <p className="text-xs font-black text-slate-800 mb-4">{item.label}</p>
                      <button 
                        onClick={() => handleProcessApproval(selectedLoan, item.key)}
                        className={`w-full py-2 rounded-xl text-[10px] font-black transition uppercase tracking-widest ${
                          selectedLoan.approvals?.[item.key] ? 'bg-red-50 text-red-600 hover:bg-red-100' : 'bg-emerald-800 text-white hover:bg-emerald-900'
                        }`}
                      >
                        {selectedLoan.approvals?.[item.key] ? 'Batal' : 'Setujui'}
                      </button>
                    </div>
                  ))}
                </div>
              </div>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

function UserDashboard({ loans, setView, user }) {
  const myLoans = loans.filter(l => l.nama === user.name || l.nama === 'Budi Santoso');

  return (
    <div className="space-y-10 animate-in fade-in slide-in-from-top-4 duration-500">
      <div className="flex flex-col md:flex-row md:items-center justify-between gap-6 bg-emerald-800 p-10 rounded-[40px] text-white shadow-2xl shadow-emerald-800/30">
        <div>
          <h2 className="text-4xl font-black italic tracking-tighter">Halo, {user.name}!</h2>
          <p className="text-emerald-200 font-medium mt-1">Digital pinjaman Koperasi Mendis Mandiri - Bunga 1% Flat.</p>
        </div>
        <button 
          onClick={() => setView('form')}
          className="bg-white text-emerald-900 font-black py-4 px-10 rounded-2xl hover:bg-emerald-50 shadow-lg transition transform active:scale-95 flex items-center uppercase text-sm tracking-widest"
        >
          <PlusCircle className="mr-3 w-6 h-6" /> Pengajuan Baru
        </button>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 text-sm">
        {myLoans.map((loan) => {
          const calc = calculateInstallment(loan.jumlah, loan.tenor);
          return (
            <div key={loan.id} className="bg-white rounded-[32px] border-2 border-slate-100 shadow-sm p-8 space-y-6 hover:border-emerald-200 transition-all group relative overflow-hidden">
              <div className="flex justify-between items-start">
                <div className="bg-slate-100 px-4 py-1 rounded-full text-[10px] font-black text-slate-400 uppercase tracking-widest">
                  {loan.id}
                </div>
                <span className={`px-4 py-1 rounded-full text-[10px] font-black uppercase tracking-widest ${
                  loan.status === 'Approved' ? 'bg-emerald-100 text-emerald-700' : 'bg-amber-100 text-amber-700'
                }`}>
                  {loan.status}
                </span>
              </div>
              
              <div>
                <p className="text-[10px] font-black text-slate-400 uppercase tracking-widest mb-1">Pinjaman Pokok</p>
                <h3 className="text-2xl font-black text-emerald-900 tracking-tight">{formatCurrency(loan.jumlah)}</h3>
                <div className="flex items-center text-emerald-600 mt-1 font-bold">
                  <Percent className="w-3 h-3 mr-1" />
                  <p className="text-[10px] uppercase tracking-tighter">Bunga 1% / Bulan</p>
                </div>
              </div>

              <div className="pt-6 border-t border-slate-50 flex items-center justify-between">
                <div>
                  <p className="text-[10px] text-slate-400 uppercase font-black tracking-widest">Angsuran / Bln</p>
                  <p className="text-sm font-black text-emerald-800">{formatCurrency(calc.total)}</p>
                </div>
                <div className="text-right">
                  <p className="text-[10px] text-slate-400 uppercase font-black tracking-widest">Tenor</p>
                  <p className="text-sm font-black text-slate-800">{loan.tenor} Bulan</p>
                </div>
              </div>
            </div>
          )
        })}
      </div>
    </div>
  );
}

function LoanForm({ onSubmit, onCancel }) {
  const [formData, setFormData] = useState({
    jenisPermohonan: 'Baru',
    adaPerjanjian: 'Ada',
    nama: '',
    jenisKelamin: 'Pria',
    noAnggota: '',
    nik: '',
    noRek: '',
    jabatan: '',
    departemen: '',
    hp: '',
    tujuan: '',
    jumlah: 0,
    tenor: 12
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const newLoan = {
      ...formData,
      id: `KPR-${Math.floor(Math.random() * 1000).toString().padStart(3, '0')}`,
      status: 'Pending',
      tglPengajuan: new Date().toLocaleDateString('id-ID'),
      jumlah: Number(formData.jumlah),
      tenor: Number(formData.tenor),
      approvals: { hod: false, hrga: false, ketua: false }
    };
    onSubmit(newLoan);
  };

  const calc = calculateInstallment(formData.jumlah, formData.tenor);

  return (
    <div className="max-w-4xl mx-auto animate-in fade-in slide-in-from-bottom-8 duration-700">
      <div className="bg-white rounded-[40px] shadow-2xl overflow-hidden border border-slate-100">
        <div className="bg-emerald-800 text-white p-12">
          <h2 className="text-3xl font-black mb-2 text-center tracking-tight uppercase">Permohonan Kredit Digital</h2>
          <p className="text-center text-emerald-200 text-xs font-bold italic opacity-80 uppercase tracking-widest">Koperasi Mendis Mandiri - Integrated System</p>
        </div>

        <form onSubmit={handleSubmit} className="p-10 md:p-14 space-y-12">
          {/* Metadata */}
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6 p-8 bg-slate-50 rounded-[32px] border border-slate-100">
            <div className="space-y-4">
              <label className="block text-[10px] font-black text-slate-400 uppercase tracking-widest">Jenis Permohonan</label>
              <div className="flex flex-wrap gap-3">
                {['Baru', 'Perpanjangan', 'Penambahan'].map(j => (
                  <label key={j} className={`flex items-center px-4 py-2.5 rounded-xl border-2 transition cursor-pointer ${formData.jenisPermohonan === j ? 'border-emerald-600 bg-emerald-50 text-emerald-700 shadow-sm' : 'border-slate-200 text-slate-400'}`}>
                    <input type="radio" name="jenisPermohonan" value={j} checked={formData.jenisPermohonan === j} onChange={handleChange} className="hidden" />
                    <span className="text-xs font-black uppercase tracking-tighter">{j}</span>
                  </label>
                ))}
              </div>
            </div>
            <div className="space-y-4">
              <label className="block text-[10px] font-black text-slate-400 uppercase tracking-widest">Kerjasama Perjanjian</label>
              <div className="flex gap-3">
                {['Ada', 'Belum Ada'].map(j => (
                  <label key={j} className={`flex-1 flex items-center justify-center py-2.5 rounded-xl border-2 transition cursor-pointer ${formData.adaPerjanjian === j ? 'border-emerald-600 bg-emerald-50 text-emerald-700 shadow-sm' : 'border-slate-200 text-slate-400'}`}>
                    <input type="radio" name="adaPerjanjian" value={j} checked={formData.adaPerjanjian === j} onChange={handleChange} className="hidden" />
                    <span className="text-xs font-black uppercase tracking-tighter">{j}</span>
                  </label>
                ))}
              </div>
            </div>
          </div>

          {/* Form Content */}
          <div className="grid grid-cols-1 md:grid-cols-2 gap-x-12 gap-y-8">
            <div className="space-y-8">
              <div className="flex items-center space-x-4 border-b border-slate-100 pb-2">
                <User className="text-emerald-700 w-5 h-5" />
                <h3 className="font-black text-slate-800 uppercase tracking-tight">Data Diri</h3>
              </div>
              <div className="space-y-5">
                {[
                  { label: 'Nama Lengkap', name: 'nama', type: 'text' },
                  { label: 'No. Anggota', name: 'noAnggota', type: 'text' },
                  { label: 'NIK Karyawan', name: 'nik', type: 'text' },
                  { label: 'No. Rekening', name: 'noRek', type: 'text' },
                ].map(f => (
                  <div key={f.name} className="space-y-1.5">
                    <label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1">{f.label}</label>
                    <input name={f.name} type={f.type} onChange={handleChange} required className="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-4 focus:ring-emerald-100 outline-none transition font-bold text-slate-700" />
                  </div>
                ))}
              </div>
            </div>

            <div className="space-y-8">
              <div className="flex items-center space-x-4 border-b border-slate-100 pb-2">
                <ShieldCheck className="text-emerald-700 w-5 h-5" />
                <h3 className="font-black text-slate-800 uppercase tracking-tight">Pekerjaan</h3>
              </div>
              <div className="space-y-5">
                <div className="space-y-1.5">
                  <label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1">Departemen</label>
                  <select name="departemen" onChange={handleChange} required className="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-4 focus:ring-emerald-100 outline-none font-bold text-slate-700">
                    <option value="">Pilih Departemen</option>
                    {DEPARTMENTS.map(dept => (
                      <option key={dept} value={dept}>{dept}</option>
                    ))}
                  </select>
                </div>
                {[
                  { label: 'Jabatan', name: 'jabatan', type: 'text' },
                  { label: 'No. Handphone/WA', name: 'hp', type: 'tel' },
                ].map(f => (
                  <div key={f.name} className="space-y-1.5">
                    <label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1">{f.label}</label>
                    <input name={f.name} type={f.type} onChange={handleChange} required className="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-4 focus:ring-emerald-100 outline-none transition font-bold text-slate-700" />
                  </div>
                ))}
                <div className="space-y-1.5">
                  <label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1">Jenis Kelamin</label>
                  <div className="flex gap-4">
                    {['Pria', 'Wanita'].map(jk => (
                      <label key={jk} className={`flex-1 flex items-center justify-center py-3.5 rounded-2xl border-2 transition cursor-pointer font-black text-xs ${formData.jenisKelamin === jk ? 'border-emerald-600 bg-emerald-50 text-emerald-800' : 'border-slate-100 text-slate-400'}`}>
                        <input type="radio" name="jenisKelamin" value={jk} checked={formData.jenisKelamin === jk} onChange={handleChange} className="hidden" />
                        {jk}
                      </label>
                    ))}
                  </div>
                </div>
              </div>
            </div>
          </div>

          {/* Loan Section */}
          <section className="space-y-8 pt-6">
            <div className="flex items-center space-x-4">
              <Calculator className="text-emerald-700 w-6 h-6" />
              <h3 className="text-xl font-black text-slate-800 uppercase tracking-tight">Perincian Kredit & Cicilan</h3>
            </div>
            
            <div className="grid grid-cols-1 md:grid-cols-2 gap-10 items-start text-sm">
              <div className="space-y-6">
                <div className="space-y-1.5">
                  <label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1">Tujuan Kredit</label>
                  <textarea name="tujuan" onChange={handleChange} required rows="3" placeholder="Contoh: Biaya Rumah Tangga..." className="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-4 focus:ring-emerald-100 outline-none font-medium"></textarea>
                </div>
                <div className="grid grid-cols-2 gap-4">
                  <div className="space-y-1.5">
                    <label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1">Jumlah Pinjaman</label>
                    <div className="relative">
                      <span className="absolute left-4 top-4 font-black text-slate-400">Rp</span>
                      <input name="jumlah" type="number" onChange={handleChange} required className="w-full pl-10 pr-4 py-4 bg-emerald-50 border border-emerald-100 rounded-2xl focus:ring-4 focus:ring-emerald-100 outline-none font-black text-emerald-800" />
                    </div>
                  </div>
                  <div className="space-y-1.5">
                    <label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1">Tenor (Bulan)</label>
                    <select name="tenor" onChange={handleChange} className="w-full px-4 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:ring-4 focus:ring-emerald-100 outline-none font-black">
                      {[3, 6, 12, 18, 24, 36].map(m => <option key={m} value={m}>{m} Bulan</option>)}
                    </select>
                  </div>
                </div>
              </div>

              {/* Installment Summary Card */}
              <div className="bg-emerald-900 rounded-[40px] p-10 text-white relative overflow-hidden shadow-2xl shadow-emerald-900/40">
                <div className="absolute top-0 right-0 p-4 opacity-5">
                  <Calculator className="w-40 h-40" />
                </div>
                <div className="relative z-10 space-y-8">
                  <div className="flex justify-between items-center">
                    <p className="text-[10px] font-black text-emerald-400 uppercase tracking-widest">Estimasi Cicilan Bulanan</p>
                    <span className="bg-emerald-500 text-[10px] font-black px-3 py-1 rounded-full uppercase tracking-widest shadow-lg">Bunga 1%</span>
                  </div>
                  
                  <div>
                    <h4 className="text-4xl font-black tracking-tighter">{formatCurrency(calc.total)}</h4>
                    <p className="text-[10px] font-bold text-emerald-300 mt-1 uppercase tracking-widest">Total Bayar per Bulan</p>
                  </div>

                  <div className="grid grid-cols-2 gap-4 pt-8 border-t border-emerald-800">
                    <div>
                      <p className="text-[10px] text-emerald-400 font-black uppercase">Pokok</p>
                      <p className="font-bold text-sm">{formatCurrency(calc.base)}</p>
                    </div>
                    <div>
                      <p className="text-[10px] text-emerald-400 font-black uppercase">Bunga 1%</p>
                      <p className="font-bold text-sm">{formatCurrency(calc.interest)}</p>
                    </div>
                  </div>

                  <p className="text-[9px] italic text-emerald-400/80 leading-relaxed border-t border-emerald-800/50 pt-4 uppercase tracking-tighter">
                    *Terbilang (Pokok): {formData.jumlah > 0 ? `${numberToWords(formData.jumlah)} Rupiah` : '-'}
                  </p>
                </div>
              </div>
            </div>
          </section>

          {/* Final Action */}
          <div className="flex flex-col-reverse md:flex-row md:justify-end gap-6 pt-10 border-t border-slate-50">
            <button type="button" onClick={onCancel} className="px-10 py-4 text-slate-400 font-black rounded-2xl hover:text-red-600 transition tracking-widest text-xs uppercase">
              Batal
            </button>
            <button type="submit" className="px-14 py-5 bg-emerald-800 text-white font-black rounded-3xl hover:bg-emerald-900 shadow-2xl shadow-emerald-800/30 transition transform active:scale-95 tracking-widest text-xs uppercase">
              Kirim Pengajuan
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}
