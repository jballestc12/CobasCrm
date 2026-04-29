[index.html](https://github.com/user-attachments/files/27222389/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0"/>
<title>Cobas CRM</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.2/babel.min.js"></script>
<!-- Firebase -->
<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
  import { getFirestore, collection, getDocs, addDoc, updateDoc, deleteDoc, doc, onSnapshot, setDoc } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";

  const firebaseConfig = {
    apiKey: "AIzaSyB3Z8IK5_MEW72BN_F2gFFJ3QdDmWDSKlg",
    authDomain: "cobascrm.firebaseapp.com",
    projectId: "cobascrm",
    storageBucket: "cobascrm.firebasestorage.app",
    messagingSenderId: "707601592561",
    appId: "1:707601592561:web:3633c65913d9293a257950"
  };

  const app = initializeApp(firebaseConfig);
  const db = getFirestore(app);
  window._fb = { db, collection, getDocs, addDoc, updateDoc, deleteDoc, doc, onSnapshot, setDoc };
</script>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:system-ui,sans-serif;background:#F4F6FB;-webkit-tap-highlight-color:transparent}
input,select{font-family:system-ui,sans-serif}
::-webkit-scrollbar{width:4px;height:4px}
::-webkit-scrollbar-thumb{background:#D1D9E8;border-radius:99px}
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel">
const{useState,useReducer,useMemo,useEffect,useCallback,useRef}=React;
const e=React.createElement;

const USERS_SEED=[
  {user:"admin",pass:"admin123",nombre:"Administrador",rol:"admin"},
  {user:"pao",pass:"pao123",nombre:"Pao",rol:"vendedor"},
  {user:"joe",pass:"joe123",nombre:"Joe",rol:"vendedor"},
];

const CAT_BASE=[
  {nombre:"Nevera No Frost 249L Lumina Challenger",costo:1599900,precio:2879820,categoria:"Electrodomestico",subcategoria:"Nevera",cuotaMax:14,cuotaVal:200000},
  {nombre:"Lavadora",costo:1195000,precio:2151000,categoria:"Electrodomestico",subcategoria:"Lavadora",cuotaMax:11,cuotaVal:200000},
  {nombre:"Nevera Grande",costo:2499000,precio:4498200,categoria:"Electrodomestico",subcategoria:"Nevera",cuotaMax:22,cuotaVal:200000},
  {nombre:"Nevera Electrolux 173L Negra",costo:1099000,precio:1978200,categoria:"Electrodomestico",subcategoria:"Nevera",cuotaMax:10,cuotaVal:200000},
  {nombre:"Nevera Hisense 206L BCD205",costo:1099000,precio:1978200,categoria:"Electrodomestico",subcategoria:"Nevera",cuotaMax:10,cuotaVal:200000},
  {nombre:"Nevera Electrolux 197L Inverter Gris",costo:1329000,precio:2392200,categoria:"Electrodomestico",subcategoria:"Nevera",cuotaMax:12,cuotaVal:200000},
  {nombre:"Nevera Hisense 177L Monopuerta",costo:979000,precio:1762200,categoria:"Electrodomestico",subcategoria:"Nevera",cuotaMax:9,cuotaVal:200000},
  {nombre:"Nevera Whirlpool 234L",costo:1700000,precio:3060000,categoria:"Electrodomestico",subcategoria:"Nevera",cuotaMax:15,cuotaVal:200000},
  {nombre:"Abanico Recargable Panel Solar GD-314",costo:274900,precio:494820,categoria:"Electrodomestico",subcategoria:"Abanico",cuotaMax:2,cuotaVal:200000},
  {nombre:"Ventilador Recargable Sankey 16 pulgadas",costo:359900,precio:647820,categoria:"Electrodomestico",subcategoria:"Abanico",cuotaMax:3,cuotaVal:200000},
  {nombre:"Ventilador Recargable Sankey Radio 12 Pulg",costo:279900,precio:503820,categoria:"Electrodomestico",subcategoria:"Abanico",cuotaMax:3,cuotaVal:200000},
  {nombre:"Ventilador Solar LED",costo:266000,precio:478800,categoria:"Electrodomestico",subcategoria:"Abanico",cuotaMax:2,cuotaVal:200000},
  {nombre:"Juego Ollas Acero Quirurgico 15 Piezas",costo:314900,precio:692780,categoria:"Hogar",subcategoria:"Bateria",cuotaMax:3,cuotaVal:200000},
  {nombre:"Bateria Cocina Aluminio 9 Piezas",costo:149900,precio:299800,categoria:"Hogar",subcategoria:"Bateria",cuotaMax:1,cuotaVal:200000},
  {nombre:"Bateria Tramontina Victoria 38 Piezas",costo:349000,precio:698000,categoria:"Hogar",subcategoria:"Bateria",cuotaMax:3,cuotaVal:200000},
  {nombre:"Licuadora Ninja Crushing BL610 1000W",costo:379000,precio:682200,categoria:"Electrodomestico",subcategoria:"Licuadora",cuotaMax:3,cuotaVal:200000},
  {nombre:"Licuadora Ninja Detect Pro TB301",costo:599900,precio:1079820,categoria:"Electrodomestico",subcategoria:"Licuadora",cuotaMax:5,cuotaVal:200000},
  {nombre:"Licuadora Ninja Clasica BE200LAA",costo:375900,precio:676620,categoria:"Electrodomestico",subcategoria:"Licuadora",cuotaMax:3,cuotaVal:200000},
  {nombre:"Bateria IMUSA 18 Piezas Antiadherente",costo:658710,precio:1251549,categoria:"Hogar",subcategoria:"Bateria",cuotaMax:6,cuotaVal:200000},
  {nombre:"TV Kalley 40 FHD QLED Smart",costo:799000,precio:1598000,categoria:"Electrodomestico",subcategoria:"TV",cuotaMax:8,cuotaVal:200000},
  {nombre:"TV Kalley 43 FHD QLED Smart",costo:999900,precio:1849815,categoria:"Electrodomestico",subcategoria:"TV",cuotaMax:9,cuotaVal:200000},
  {nombre:"TV LG 50 4K UHD Smart IA",costo:1599900,precio:2959815,categoria:"Electrodomestico",subcategoria:"TV",cuotaMax:10,cuotaVal:300000},
  {nombre:"TV Kalley 32 LED Smart Google",costo:619900,precio:1239800,categoria:"Electrodomestico",subcategoria:"TV",cuotaMax:6,cuotaVal:200000},
  {nombre:"Celular Motorola G86 Power 256GB 5G",costo:899950,precio:1799900,categoria:"Celular",subcategoria:"Celular",cuotaMax:6,cuotaVal:300000},
  {nombre:"Celular Redmi 15 256GB 4G Negro",costo:709050,precio:1418100,categoria:"Celular",subcategoria:"Celular",cuotaMax:5,cuotaVal:300000},
  {nombre:"Celular Nubia Neo 3 GT 256GB 5G",costo:949900,precio:1899800,categoria:"Celular",subcategoria:"Celular",cuotaMax:6,cuotaVal:300000},
  {nombre:"Juego Comedor 6 Puestos Denver",costo:879900,precio:1759800,categoria:"Hogar",subcategoria:"Comedor",cuotaMax:6,cuotaVal:300000},
  {nombre:"Sofa Esquinero Gris Tela Antifluidos",costo:899900,precio:1799800,categoria:"Hogar",subcategoria:"Muebles",cuotaMax:6,cuotaVal:300000},
  {nombre:"Sofa Cama Valencia Gris + Puff",costo:999900,precio:1999800,categoria:"Hogar",subcategoria:"Muebles",cuotaMax:7,cuotaVal:300000},
  {nombre:"Closet Atenas 6 Puertas 2 Cajones",costo:499900,precio:1049790,categoria:"Hogar",subcategoria:"Closet",cuotaMax:5,cuotaVal:200000},
  {nombre:"Closet Grecia 3 Puertas 3 Cajones",costo:599900,precio:1199800,categoria:"Hogar",subcategoria:"Closet",cuotaMax:6,cuotaVal:200000},
  {nombre:"Closet Paris 3 Puertas Espejo",costo:879900,precio:1759800,categoria:"Hogar",subcategoria:"Closet",cuotaMax:6,cuotaVal:300000},
  {nombre:"Juego Comedor Talita 4 Sillas",costo:769000,precio:1538000,categoria:"Hogar",subcategoria:"Comedor",cuotaMax:5,cuotaVal:300000},
  {nombre:"Juego Comedor Tina 4 Sillas Marron",costo:599900,precio:1199800,categoria:"Hogar",subcategoria:"Comedor",cuotaMax:6,cuotaVal:200000},
  {nombre:"Mesa TV Berlin 140x50",costo:269900,precio:539800,categoria:"Hogar",subcategoria:"Mesa TV",cuotaMax:3,cuotaVal:200000},
  {nombre:"Mesa TV Recife 200x70",costo:399900,precio:799800,categoria:"Hogar",subcategoria:"Mesa TV",cuotaMax:4,cuotaVal:200000},
  {nombre:"Mueble TV 75 180cm Soporte",costo:1039900,precio:2079800,categoria:"Hogar",subcategoria:"Mesa TV",cuotaMax:7,cuotaVal:300000},
  {nombre:"Parlante Cabina NIA 8x2 Bluetooth",costo:489515,precio:979030,categoria:"Electrodomestico",subcategoria:"Parlante",cuotaMax:5,cuotaVal:200000},
  {nombre:"Torre Sonido Recargable 12000W",costo:499000,precio:998000,categoria:"Electrodomestico",subcategoria:"Parlante",cuotaMax:5,cuotaVal:200000},
  {nombre:"Smartwatch Xiaomi Redmi Watch 5 Lite",costo:199900,precio:399800,categoria:"Accesorios",subcategoria:"Reloj",cuotaMax:2,cuotaVal:200000},
  {nombre:"Smartwatch Xiaomi Redmi Watch 5 Negro",costo:399900,precio:799800,categoria:"Accesorios",subcategoria:"Reloj",cuotaMax:4,cuotaVal:200000},
  {nombre:"Escritorio Gamer Thonet 105x60",costo:269900,precio:539800,categoria:"Gamer",subcategoria:"Mesa",cuotaMax:3,cuotaVal:200000},
];

const CATEGORIAS_BASE=[
  {nombre:"Electrodomestico",subs:["Nevera","Lavadora","Abanico","Licuadora","TV","Parlante"]},
  {nombre:"Hogar",subs:["Bateria","Comedor","Muebles","Closet","Mesa TV"]},
  {nombre:"Celular",subs:["Celular"]},
  {nombre:"Accesorios",subs:["Reloj"]},
  {nombre:"Gamer",subs:["Mesa"]},
];

function genCodigoVenta(){
  const y=new Date().getFullYear();
  const r=Math.random().toString(36).substring(2,8).toUpperCase();
  return "CB-"+y+"-"+r;
}
function ventaCodigoDisplay(v){
  if(!v)return"—";
  if(v.codigoVenta)return v.codigoVenta;
  if(v.id)return String(v.id).substring(0,8).toUpperCase();
  return"—";
}

const fmt=n=>new Intl.NumberFormat("es-CO",{style:"currency",currency:"COP",maximumFractionDigits:0}).format(n||0);
const pct=(a,b)=>b?((a-b)/b*100).toFixed(1)+"%":"0%";

function lastDay(y,m){return new Date(y,m+1,0).getDate();}
function getPayDates(fi,cuotas,tipo,dia){
  const dates=[];const start=new Date(fi+"T12:00:00");
  if(tipo==="quincenal"){
    const sd=start.getDate();let cy=start.getFullYear(),cm=start.getMonth();
    let is15=sd<(dia||15);
    for(let i=0;i<cuotas;i++){
      let day=is15?(dia||15):lastDay(cy,cm);
      if(!is15&&dia===30)day=lastDay(cy,cm);
      dates.push(`${cy}-${String(cm+1).padStart(2,"0")}-${String(day).padStart(2,"0")}`);
      if(is15){is15=false;}else{cm++;if(cm>11){cm=0;cy++;}is15=true;}
    }
  }else{
    const d=dia||15;let y=start.getFullYear(),m=start.getMonth()+1;
    if(m>11){m=0;y++;}
    for(let i=0;i<cuotas;i++){
      let mo=(m+i)%12,yr=y+Math.floor((m+i)/12);
      const maxD=lastDay(yr,mo);
      const day=d===30?maxD:Math.min(d,maxD);
      dates.push(`${yr}-${String(mo+1).padStart(2,"0")}-${String(day).padStart(2,"0")}`);
    }
  }
  return dates;
}

function printPlan(v){
  const dates=getPayDates(v.fechaInicio||v.fecha,v.cuotas,v.tipoCuota||"quincenal",v.diaCuota||15);
  const rows=dates.map((d,i)=>`<tr style="background:${i%2===0?"#F8F9FC":"#fff"}">
    <td style="padding:8px 12px;border:1px solid #E5E9F2;text-align:center;font-weight:700">${i+1}</td>
    <td style="padding:8px 12px;border:1px solid #E5E9F2;text-align:center">${d}</td>
    <td style="padding:8px 12px;border:1px solid #E5E9F2;text-align:right;font-weight:600">${fmt(v.valorCuota)}</td>
    <td style="padding:8px 12px;border:1px solid #E5E9F2;text-align:center">${i<v.pagadas?"✓ Pagada":"Pendiente"}</td>
  </tr>`).join("");
  const win=window.open("","_blank");
  win.document.write(`<!DOCTYPE html><html><head><meta charset="UTF-8"/><title>Acuerdo de Pago</title>
  <style>*{box-sizing:border-box;margin:0;padding:0}body{font-family:system-ui,sans-serif;padding:32px;color:#0D1117}</style></head><body>
  <div style="text-align:center;margin-bottom:28px">
    <div style="display:inline-flex;align-items:center;gap:10px;margin-bottom:8px">
      <div style="width:36px;height:36px;background:#1A56DB;border-radius:9px;display:flex;align-items:center;justify-content:center;font-size:18px;font-weight:900;color:#fff">C</div>
      <span style="font-size:22px;font-weight:900">Cobas CRM</span>
    </div>
    <h1 style="font-size:20px;font-weight:800;color:#1A56DB;margin-bottom:4px">ACUERDO DE PAGO</h1>
    <p style="font-size:12px;color:#6B7280">${new Date().toLocaleDateString("es-CO",{day:"2-digit",month:"long",year:"numeric"})}</p>
  </div>
  <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-bottom:24px;padding:18px;background:#F4F6FB;border-radius:12px;border:1px solid #E5E9F2">
    <div><div style="font-size:11px;color:#6B7280;margin-bottom:3px">CODIGO VENTA</div><div style="font-weight:800;font-size:15px;color:#1A56DB">${ventaCodigoDisplay(v)}</div></div>
    <div><div style="font-size:11px;color:#6B7280;margin-bottom:3px">INICIO PLAN</div><div style="font-weight:600">${v.fechaInicio||v.fecha||"—"}</div></div>
    <div><div style="font-size:11px;color:#6B7280;margin-bottom:3px">CLIENTE</div><div style="font-weight:700;font-size:15px">${v.cliente}</div>${v.telefono?`<div style="font-size:12px;color:#6B7280">${v.telefono}</div>`:""}</div>
    <div><div style="font-size:11px;color:#6B7280;margin-bottom:3px">VENDEDOR</div><div style="font-weight:700;font-size:15px">${v.vendedor}</div></div>
    <div><div style="font-size:11px;color:#6B7280;margin-bottom:3px">PRODUCTO</div><div style="font-weight:600;font-size:14px">${v.producto}</div></div>
    <div><div style="font-size:11px;color:#6B7280;margin-bottom:3px">FECHA</div><div style="font-weight:600">${v.fecha}</div></div>
    <div><div style="font-size:11px;color:#6B7280;margin-bottom:3px">VALOR TOTAL</div><div style="font-weight:800;font-size:18px;color:#1A56DB">${fmt(v.precioVenta)}</div></div>
    <div><div style="font-size:11px;color:#6B7280;margin-bottom:3px">VALOR POR CUOTA</div><div style="font-weight:800;font-size:18px;color:#10B981">${fmt(v.valorCuota)}</div></div>
    <div><div style="font-size:11px;color:#6B7280;margin-bottom:3px">TOTAL CUOTAS</div><div style="font-weight:700">${v.cuotas} cuotas ${v.tipoCuota}</div></div>
    <div><div style="font-size:11px;color:#6B7280;margin-bottom:3px">DIA DE PAGO</div><div style="font-weight:700">Dia ${v.diaCuota||15}</div></div>
  </div>
  ${v.notas?`<div style="margin-bottom:18px;padding:14px;background:#FFFBEB;border-radius:10px;border:1px solid #FDE68A"><b>NOTAS:</b> ${v.notas}</div>`:""}
  <h2 style="font-size:14px;font-weight:700;margin-bottom:12px">PLAN DE PAGOS</h2>
  <table style="width:100%;border-collapse:collapse;font-size:13px">
    <thead><tr style="background:#0A0F1E;color:#fff">
      <th style="padding:10px 12px;border:1px solid #1A2540;text-align:center">#</th>
      <th style="padding:10px 12px;border:1px solid #1A2540">Fecha</th>
      <th style="padding:10px 12px;border:1px solid #1A2540;text-align:right">Valor</th>
      <th style="padding:10px 12px;border:1px solid #1A2540;text-align:center">Estado</th>
    </tr></thead><tbody>${rows}</tbody>
  </table>
  <div style="margin-top:32px;display:grid;grid-template-columns:1fr 1fr;gap:40px">
    <div style="border-top:2px solid #0D1117;padding-top:10px;text-align:center"><div style="font-size:11px;color:#6B7280">Firma Cliente</div><div style="font-weight:600;margin-top:4px">${v.cliente}</div></div>
    <div style="border-top:2px solid #0D1117;padding-top:10px;text-align:center"><div style="font-size:11px;color:#6B7280">Firma Cobas</div><div style="font-weight:600;margin-top:4px">${v.vendedor}</div></div>
  </div>
  <script>window.onload=()=>window.print();<\/script></body></html>`);
  win.document.close();
}

function exportCSV(data,filename){
  const esc=v=>{const s=String(v==null?"":v);return s.includes(",")||s.includes('"')?`"${s.replace(/"/g,'""')}"`  :s;};
  const blob=new Blob(["\uFEFF"+data.map(r=>r.map(esc).join(",")).join("\n")],{type:"text/csv;charset=utf-8"});
  const a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download=filename;a.click();
}

const C={bg:"#F4F6FB",sb:"#0A0F1E",w:"#FFFFFF",pr:"#1A56DB",text:"#0D1117",muted:"#6B7280",border:"#E5E9F2",
  green:"#10B981",red:"#EF4444",yellow:"#F59E0B",purple:"#7C3AED",orange:"#F97316",
  sbg:"#ECFDF5",stext:"#065F46",dbg:"#FEF2F2",dtext:"#991B1B",
  wbg:"#FFFBEB",wtext:"#92400E",blbg:"#EEF3FF",bltext:"#1A56DB",pubg:"#F5F3FF",putext:"#6D28D9",
  obg:"#FFF7ED",otext:"#9A3412"};
const inp=(ex={})=>({width:"100%",padding:"10px 14px",background:C.w,border:`1.5px solid ${C.border}`,borderRadius:10,color:C.text,fontSize:14,boxSizing:"border-box",marginBottom:10,outline:"none",...ex});
const btn=(bg=C.pr,color="#fff",p="9px 16px")=>({background:bg,color,border:"none",borderRadius:10,padding:p,cursor:"pointer",fontWeight:600,fontSize:13,display:"inline-flex",alignItems:"center",gap:4});
const th={padding:"10px 12px",textAlign:"left",fontSize:11,fontWeight:700,color:C.muted,textTransform:"uppercase",letterSpacing:"0.5px",borderBottom:`1px solid ${C.border}`,background:"#FAFBFE",whiteSpace:"nowrap"};
const td=(ex={})=>({padding:"11px 12px",fontSize:13,color:C.text,borderBottom:`1px solid ${C.border}`,...ex});

function Badge({type,children}){
  const m={green:[C.sbg,C.stext],red:[C.dbg,C.dtext],yellow:[C.wbg,C.wtext],blue:[C.blbg,C.bltext],purple:[C.pubg,C.putext],gray:["#F3F4F6","#374151"],lime:["#F0FFF4","#166534"],orange:[C.obg,C.otext]};
  const[bg,tc]=m[type]||m.gray;
  return e("span",{style:{background:bg,color:tc,padding:"3px 10px",borderRadius:99,fontSize:11,fontWeight:700,whiteSpace:"nowrap",display:"inline-block"}},children);
}

function Modal({title,onClose,children,wide}){
  return e("div",{style:{position:"fixed",inset:0,background:"rgba(0,0,0,0.4)",zIndex:999,display:"flex",alignItems:"flex-start",justifyContent:"center",overflowY:"auto",padding:"16px",backdropFilter:"blur(3px)"}},
    e("div",{style:{background:C.w,borderRadius:16,padding:22,width:"100%",maxWidth:wide?700:480,boxShadow:"0 20px 60px rgba(0,0,0,0.12)",marginTop:16}},
      e("div",{style:{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:18}},
        e("h3",{style:{margin:0,color:C.text,fontSize:17,fontWeight:700}},title),
        e("button",{onClick:onClose,style:{background:"#F3F4F6",border:"none",borderRadius:8,width:30,height:30,cursor:"pointer",fontSize:14,color:C.muted}},"✕")
      ),children
    )
  );
}

function useFirestore(){
  const[catalogo,setCatalogo]=useState([]);
  const[ventas,setVentas]=useState([]);
  const[clientes,setClientes]=useState([]);
  const[usuarios,setUsuarios]=useState([]);
  const[categorias,setCategorias]=useState([]);
  const[gastos,setGastos]=useState([]);
  const[loading,setLoading]=useState(true);
  const[fbReady,setFbReady]=useState(false);
  const seedUsersDone=useRef(false);
  const seedCatsDone=useRef(false);

  useEffect(()=>{
    const check=setInterval(()=>{
      if(window._fb){clearInterval(check);setFbReady(true);}
    },100);
    return()=>clearInterval(check);
  },[]);

  useEffect(()=>{
    if(!fbReady)return;
    const{db,collection,onSnapshot,addDoc}=window._fb;

    const u1=onSnapshot(collection(db,"catalogo"),snap=>{
      const docs=snap.docs.map(d=>({...d.data(),id:d.id}));
      setCatalogo(docs);
      if(docs.length===0){
        CAT_BASE.forEach(p=>addDoc(collection(db,"catalogo"),p));
      }
    });
    const u2=onSnapshot(collection(db,"ventas"),snap=>{
      setVentas(snap.docs.map(d=>({...d.data(),id:d.id})));
    });
    const u3=onSnapshot(collection(db,"clientes"),snap=>{
      setClientes(snap.docs.map(d=>({...d.data(),id:d.id})));
    });
    const u4=onSnapshot(collection(db,"usuarios"),snap=>{
      const docs=snap.docs.map(d=>({...d.data(),id:d.id}));
      if(docs.length===0&&!seedUsersDone.current){
        seedUsersDone.current=true;
        USERS_SEED.forEach(u=>addDoc(collection(db,"usuarios"),{user:u.user,pass:u.pass,nombre:u.nombre,rol:u.rol}));
      }
      setUsuarios(docs);
      setLoading(false);
    });
    const u5=onSnapshot(collection(db,"categorias"),snap=>{
      const docs=snap.docs.map(d=>({...d.data(),id:d.id}));
      setCategorias(docs);
      if(docs.length===0&&!seedCatsDone.current){
        seedCatsDone.current=true;
        CATEGORIAS_BASE.forEach(c=>addDoc(collection(db,"categorias"),c));
      }
    });
    const u6=onSnapshot(collection(db,"gastos"),snap=>{
      setGastos(snap.docs.map(d=>({...d.data(),id:d.id})));
    });
    return()=>{u1();u2();u3();u4();u5();u6();};
  },[fbReady]);

  const addProd=async(p)=>{const{db,collection,addDoc}=window._fb;await addDoc(collection(db,"catalogo"),p);};
  const updProd=async(p)=>{const{db,doc,updateDoc}=window._fb;const{id,...data}=p;await updateDoc(doc(db,"catalogo",id),data);};
  const delProd=async(id)=>{const{db,doc,deleteDoc}=window._fb;await deleteDoc(doc(db,"catalogo",id));};

  const addVenta=async(v)=>{
    const{db,collection,addDoc}=window._fb;
    const payload={...v};
    if(!payload.codigoVenta)payload.codigoVenta=genCodigoVenta();
    await addDoc(collection(db,"ventas"),payload);
  };
  const updVenta=async(v)=>{const{db,doc,updateDoc}=window._fb;const{id,...data}=v;await updateDoc(doc(db,"ventas",id),data);};
  const delVenta=async(id)=>{const{db,doc,deleteDoc}=window._fb;await deleteDoc(doc(db,"ventas",id));};
  const setPagadas=async(id,n,cuotas)=>{const{db,doc,updateDoc}=window._fb;await updateDoc(doc(db,"ventas",id),{pagadas:Math.max(0,Math.min(n,cuotas))});};

  const addCliente=async(c)=>{const{db,collection,addDoc}=window._fb;await addDoc(collection(db,"clientes"),c);};
  const updCliente=async(c)=>{const{db,doc,updateDoc}=window._fb;const{id,...data}=c;await updateDoc(doc(db,"clientes",id),data);};
  const delCliente=async(id)=>{const{db,doc,deleteDoc}=window._fb;await deleteDoc(doc(db,"clientes",id));};

  const addUsuario=async(u)=>{const{db,collection,addDoc}=window._fb;await addDoc(collection(db,"usuarios"),{user:u.user,pass:u.pass,nombre:u.nombre,rol:u.rol});};
  const updUsuario=async(u)=>{
    const{db,doc,updateDoc}=window._fb;
    const data={user:u.user,nombre:u.nombre,rol:u.rol};
    if(u.pass&&String(u.pass).trim())data.pass=String(u.pass).trim();
    await updateDoc(doc(db,"usuarios",u.id),data);
  };
  const delUsuario=async(id)=>{const{db,doc,deleteDoc}=window._fb;await deleteDoc(doc(db,"usuarios",id));};

  // Categorias
  const addCategoria=async(c)=>{const{db,collection,addDoc}=window._fb;await addDoc(collection(db,"categorias"),{nombre:c.nombre,subs:c.subs||[]});};
  const updCategoria=async(c)=>{const{db,doc,updateDoc}=window._fb;const{id,...data}=c;await updateDoc(doc(db,"categorias",id),data);};
  const delCategoria=async(id)=>{const{db,doc,deleteDoc}=window._fb;await deleteDoc(doc(db,"categorias",id));};

  // Gastos
  const addGasto=async(g)=>{const{db,collection,addDoc}=window._fb;await addDoc(collection(db,"gastos"),g);};
  const updGasto=async(g)=>{const{db,doc,updateDoc}=window._fb;const{id,...data}=g;await updateDoc(doc(db,"gastos",id),data);};
  const delGasto=async(id)=>{const{db,doc,deleteDoc}=window._fb;await deleteDoc(doc(db,"gastos",id));};

  return{catalogo,ventas,clientes,usuarios,categorias,gastos,loading,
    addProd,updProd,delProd,addVenta,updVenta,delVenta,setPagadas,
    addCliente,updCliente,delCliente,addUsuario,updUsuario,delUsuario,
    addCategoria,updCategoria,delCategoria,addGasto,updGasto,delGasto};
}

function Login({onLogin,usuarios}){
  const[u,setU]=useState("");const[p,setP]=useState("");const[err,setErr]=useState("");const[show,setShow]=useState(false);
  const go=()=>{
    const usr=usuarios.find(x=>x.user===u.trim()&&x.pass===p);
    if(usr)onLogin({id:usr.id,user:usr.user,nombre:usr.nombre,rol:usr.rol});
    else setErr("Usuario o contrasena incorrectos");
  };
  return e("div",{style:{minHeight:"100vh",display:"flex",flexWrap:"wrap"}},
    e("div",{style:{flex:"1 1 280px",minHeight:200,background:"linear-gradient(135deg,#0A0F1E,#0D1B3E)",position:"relative",overflow:"hidden",display:"flex",flexDirection:"column",justifyContent:"space-between",padding:"32px"}},
      e("svg",{style:{position:"absolute",inset:0,width:"100%",height:"100%"},viewBox:"0 0 600 800",preserveAspectRatio:"xMidYMid slice"},
        e("defs",null,e("radialGradient",{id:"rg1"},e("stop",{offset:"0%",stopColor:"#1A56DB",stopOpacity:"0.5"}),e("stop",{offset:"100%",stopColor:"#0A0F1E",stopOpacity:"0"})),e("radialGradient",{id:"rg2"},e("stop",{offset:"0%",stopColor:"#7C3AED",stopOpacity:"0.35"}),e("stop",{offset:"100%",stopColor:"#0A0F1E",stopOpacity:"0"}))),
        e("circle",{cx:"180",cy:"240",r:"280",fill:"url(#rg1)"},e("animateTransform",{attributeName:"transform",type:"translate",values:"0,0;40,20;-20,40;0,0",dur:"9s",repeatCount:"indefinite"})),
        e("circle",{cx:"420",cy:"560",r:"220",fill:"url(#rg2)"},e("animateTransform",{attributeName:"transform",type:"translate",values:"0,0;-30,15;20,-30;0,0",dur:"12s",repeatCount:"indefinite"}))
      ),
      e("div",{style:{position:"relative",zIndex:1,display:"flex",alignItems:"center",gap:10}},e("div",{style:{width:32,height:32,background:C.pr,borderRadius:8,display:"flex",alignItems:"center",justifyContent:"center",fontSize:16,fontWeight:900,color:"#fff"}},"C"),e("span",{style:{color:"#fff",fontWeight:800,fontSize:16}},"Cobas CRM")),
      e("div",{style:{position:"relative",zIndex:1}},e("h1",{style:{color:"#fff",fontSize:"clamp(26px,5vw,48px)",fontWeight:900,lineHeight:1.1,letterSpacing:"-1.5px",marginBottom:10}},"Compra ",e("span",{style:{color:"#93C5FD"}},"inteligente."),e("br"),"Crecimiento ",e("span",{style:{color:"#93C5FD"}},"real.")),e("p",{style:{color:"rgba(255,255,255,0.38)",fontSize:13,lineHeight:1.6}},"Gestiona ventas, cuotas y clientes — datos en la nube.")),
      e("div",{style:{position:"relative",zIndex:1,display:"flex",gap:24}},[["49+","Productos"],["3","Vendedores"],["☁","Firebase"]].map(([n,l])=>e("div",{key:l},e("div",{style:{color:"#93C5FD",fontSize:18,fontWeight:900}},n),e("div",{style:{color:"rgba(255,255,255,0.38)",fontSize:11}},l))))
    ),
    e("div",{style:{flex:"1 1 280px",display:"flex",alignItems:"center",justifyContent:"center",background:C.bg,padding:"32px 20px"}},
      e("div",{style:{width:"100%",maxWidth:340}},
        e("h2",{style:{color:C.text,fontSize:22,fontWeight:800,marginBottom:4}},"Iniciar sesion"),
        e("p",{style:{color:C.muted,fontSize:13,marginBottom:22}},"Accede a tu panel"),
        e("label",{style:{fontSize:11,fontWeight:700,color:C.muted,display:"block",marginBottom:4,textTransform:"uppercase"}},"Usuario"),
        e("input",{style:inp(),placeholder:"tu_usuario",value:u,onChange:x=>setU(x.target.value),onKeyDown:x=>x.key==="Enter"&&go(),autoComplete:"off"}),
        e("label",{style:{fontSize:11,fontWeight:700,color:C.muted,display:"block",marginBottom:4,textTransform:"uppercase"}},"Contrasena"),
        e("div",{style:{position:"relative",marginBottom:8}},
          e("input",{style:inp({marginBottom:0,paddingRight:44}),type:show?"text":"password",placeholder:"••••••••",value:p,onChange:x=>setP(x.target.value),onKeyDown:x=>x.key==="Enter"&&go()}),
          e("button",{onClick:()=>setShow(!show),style:{position:"absolute",right:12,top:"50%",transform:"translateY(-50%)",background:"none",border:"none",cursor:"pointer",color:C.muted,fontSize:14,padding:0}},show?"🙈":"👁")
        ),
        err&&e("div",{style:{color:C.red,fontSize:12,marginBottom:8,padding:"8px 12px",background:C.dbg,borderRadius:8}},"⚠ "+err),
        e("button",{onClick:go,style:{...btn(C.pr,"#fff","12px"),width:"100%",fontSize:15,borderRadius:12,justifyContent:"center",marginTop:4}},"Ingresar →")
      )
    )
  );
}

// ── MODAL VENTA — con autocompletado de telefono al seleccionar cliente ─
function ModalVenta({venta,catalogo,clientes,categorias,auth,onSave,onClose}){
  const isEdit=!!venta?.id;
  const hoy=new Date().toISOString().slice(0,10);
  const[f,setF]=useState(venta?{...venta}:{fecha:hoy,fechaInicio:hoy,tipoCuota:"quincenal",diaCuota:15,cantidad:1,pagadas:0,vendedor:auth?.nombre||""});
  const[catSel,setCatSel]=useState(()=>{if(venta?.producto){const p=catalogo.find(x=>x.nombre===venta.producto);return p?.categoria||"Todos";}return"Todos";});
  const[step,setStep]=useState(1);
  const[saving,setSaving]=useState(false);

  const set=(k,v)=>setF(p=>({...p,[k]:v}));
  const cats=["Todos",...new Set(catalogo.map(p=>p.categoria))];
  const prodsFilt=catalogo.filter(p=>catSel==="Todos"||p.categoria===catSel);

  const precioVenta=+f.precioVenta||0;
  const costo=+f.costo||0;
  const margen=costo>0?((precioVenta-costo)/costo*100).toFixed(1):0;
  const ganancia=precioVenta-costo;
  const valorCuota=+f.valorCuota||0;
  const cuotasCalc=valorCuota>0?Math.ceil(precioVenta/valorCuota):0;
  const cuotasFinal=+f.cuotas||cuotasCalc;

  const payDates=useMemo(()=>{
    if(!f.fechaInicio||!cuotasFinal||!valorCuota)return[];
    return getPayDates(f.fechaInicio,cuotasFinal,f.tipoCuota||"quincenal",+f.diaCuota||15);
  },[f.fechaInicio,cuotasFinal,f.tipoCuota,f.diaCuota,valorCuota]);

  function handleCliente(nombre){
    set("cliente",nombre);
    // Autocompletar telefono y email si existe el cliente
    const cli=clientes.find(c=>c.nombre.toLowerCase()===nombre.toLowerCase().trim());
    if(cli){
      setF(p=>({...p,cliente:cli.nombre,telefono:cli.tel||p.telefono||""}));
    }
  }

  function handleProd(nombre){
    const prod=catalogo.find(p=>p.nombre===nombre);
    if(prod)setF(p=>({...p,producto:nombre,precioBase:prod.precio,precioVenta:prod.precio,costo:prod.costo,valorCuota:prod.cuotaVal||200000}));
    else set("producto",nombre);
  }

  async function handleSave(){
    if(!f.fecha||!(f.fechaInicio||f.fecha))return alert("Indica la fecha de la venta");
    if(!String(f.cliente||"").trim())return alert("El nombre del cliente es obligatorio");
    if(!String(f.producto||"").trim())return alert("Selecciona o indica el producto");
    if(!precioVenta||precioVenta<=0)return alert("Indica un precio de venta valido");
    if(!valorCuota||valorCuota<=0)return alert("Indica el valor por cuota");
    if(!String(f.telefono||"").trim()){
      if(!window.confirm("No ingresaste telefono del cliente. ¿Deseas continuar de todos modos?"))return;
    }
    setSaving(true);
    const vend=auth?.rol==="vendedor"?(auth.nombre||""):(String(f.vendedor||"").trim()||auth?.nombre||"");
    await onSave({...f,vendedor:vend,precioVenta,costo,cuotas:cuotasFinal,valorCuota,cantidad:+f.cantidad||1,pagadas:+f.pagadas||0});
    setSaving(false);
    onClose();
  }

  const today=new Date();
  const lbl={fontSize:11,fontWeight:700,color:C.muted,display:"block",marginBottom:4,textTransform:"uppercase"};

  return e(Modal,{title:(isEdit?"Editar":"Nueva")+" Venta",onClose,wide:true},
    e("div",{style:{display:"flex",gap:6,marginBottom:18}},
      e("button",{onClick:()=>setStep(1),style:{...btn(step===1?C.pr:"#F3F4F6",step===1?"#fff":C.muted,"7px 14px"),flex:1,justifyContent:"center",borderRadius:8,fontSize:12}},"1. Datos"),
      e("button",{onClick:()=>setStep(2),style:{...btn(step===2?C.pr:"#F3F4F6",step===2?"#fff":C.muted,"7px 14px"),flex:1,justifyContent:"center",borderRadius:8,fontSize:12}},"2. Plan de cuotas")
    ),
    step===1&&e("div",null,
      e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}},
        e("div",null,e("label",{style:lbl},"FECHA"),e("input",{style:inp({marginBottom:0}),type:"date",value:f.fecha||hoy,onChange:x=>{set("fecha",x.target.value);set("fechaInicio",x.target.value);}})),
        e("div",null,e("label",{style:lbl},"VENDEDOR"),e("input",{style:inp({marginBottom:0,opacity:auth?.rol==="vendedor"?0.85:1}),value:auth?.rol==="vendedor"?(auth.nombre||""):(f.vendedor||""),readOnly:auth?.rol==="vendedor",onChange:x=>auth?.rol!=="vendedor"&&set("vendedor",x.target.value)}))
      ),e("div",{style:{height:8}}),
      e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}},
        e("div",null,e("label",{style:lbl},"CLIENTE *"),e("input",{style:inp({marginBottom:0}),placeholder:"Nombre del cliente",value:f.cliente||"",onChange:x=>handleCliente(x.target.value),list:"clist"}),e("datalist",{id:"clist"},clientes.map(c=>e("option",{key:c.id,value:c.nombre})))),
        e("div",null,e("label",{style:lbl},"TELEFONO (recomendado)"),e("input",{style:inp({marginBottom:0}),placeholder:"Celular",value:f.telefono||"",onChange:x=>set("telefono",x.target.value)}),e("div",{style:{fontSize:10,color:C.muted,marginTop:-4,marginBottom:4}},"Recomendado para seguimiento y contacto"))
      ),e("div",{style:{height:10}}),
      e("label",{style:lbl},"CATEGORIA"),
      e("div",{style:{display:"flex",gap:5,flexWrap:"wrap",marginBottom:8}},
        cats.map(c=>e("button",{key:c,onClick:()=>setCatSel(c),style:{...btn(catSel===c?C.pr:"#F3F4F6",catSel===c?"#fff":C.muted,"5px 10px"),borderRadius:7,fontSize:11}},c))
      ),
      e("label",{style:lbl},"PRODUCTO *"),
      e("select",{style:inp(),value:f.producto||"",onChange:x=>handleProd(x.target.value)},
        e("option",{value:""},"— Seleccionar —"),
        prodsFilt.map(p=>e("option",{key:p.id,value:p.nombre},p.nombre+" — "+fmt(p.precio)))
      ),
      e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}},
        e("div",null,e("label",{style:lbl},"PRECIO CATALOGO"),e("input",{style:inp({marginBottom:0,background:"#FAFBFE",color:C.muted}),value:fmt(f.precioBase||0),readOnly:true})),
        e("div",null,e("label",{style:lbl},"PRECIO DE VENTA *"),e("input",{style:inp({marginBottom:0}),type:"number",placeholder:"Precio acordado",value:f.precioVenta||"",onChange:x=>set("precioVenta",x.target.value)}))
      ),
      (precioVenta>0&&costo>0)&&e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10,marginBottom:8,marginTop:4}},
        e("div",{style:{background:+margen>=0?C.sbg:C.dbg,borderRadius:10,padding:"10px 14px"}},e("div",{style:{fontSize:10,color:C.muted,marginBottom:2}},"MARGEN"),e("div",{style:{fontSize:16,fontWeight:800,color:+margen>=0?C.green:C.red}},margen+"%")),
        e("div",{style:{background:C.sbg,borderRadius:10,padding:"10px 14px"}},e("div",{style:{fontSize:10,color:C.muted,marginBottom:2}},"GANANCIA"),e("div",{style:{fontSize:16,fontWeight:800,color:C.green}},fmt(ganancia)))
      ),
      e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}},
        e("div",null,e("label",{style:lbl},"TIPO DE CUOTA"),e("select",{style:inp({marginBottom:0}),value:f.tipoCuota||"quincenal",onChange:x=>set("tipoCuota",x.target.value)},e("option",{value:"quincenal"},"Quincenal"),e("option",{value:"mensual"},"Mensual"))),
        e("div",null,e("label",{style:lbl},"DIA DE PAGO"),e("select",{style:inp({marginBottom:0}),value:f.diaCuota||15,onChange:x=>set("diaCuota",+x.target.value)},e("option",{value:15},"Dia 15"),e("option",{value:30},"Dia 30 / Fin de mes")))
      ),e("div",{style:{height:6}}),
      e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}},
        e("div",null,e("label",{style:lbl},"VALOR POR CUOTA *"),e("input",{style:inp({marginBottom:0}),type:"number",placeholder:"Ej: 200000",value:f.valorCuota||"",onChange:x=>set("valorCuota",x.target.value)})),
        e("div",null,e("label",{style:lbl},"# CUOTAS"),e("input",{style:inp({marginBottom:0}),type:"number",placeholder:"Auto",value:f.cuotas||"",onChange:x=>set("cuotas",x.target.value)}),cuotasCalc>0&&!f.cuotas&&e("div",{style:{fontSize:11,color:C.pr,marginTop:3}},"→ Auto: "+cuotasCalc))
      ),
      isEdit&&e("div",null,e("div",{style:{height:6}}),e("label",{style:lbl},"CUOTAS PAGADAS"),e("input",{style:inp({marginBottom:0}),type:"number",min:0,max:cuotasFinal,value:f.pagadas||0,onChange:x=>set("pagadas",Math.min(+x.target.value,cuotasFinal))})),
      e("div",{style:{height:8}}),
      e("input",{style:inp(),placeholder:"Notas (opcional)",value:f.notas||"",onChange:x=>set("notas",x.target.value)}),
      e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}},
        e("button",{onClick:()=>setStep(2),style:{...btn("#F3F4F6",C.pr,"11px"),borderRadius:12,justifyContent:"center"}},"Ver plan →"),
        e("button",{onClick:handleSave,disabled:saving,style:{...btn(saving?"#9CA3AF":C.pr,"#fff","11px"),borderRadius:12,justifyContent:"center"}},saving?"Guardando...":isEdit?"Guardar cambios":"Registrar venta")
      )
    ),
    step===2&&e("div",null,
      e("div",{style:{background:C.blbg,borderRadius:12,padding:"12px 14px",marginBottom:14,display:"grid",gridTemplateColumns:"1fr 1fr",gap:8}},
        e("div",null,e("div",{style:{fontSize:10,color:C.muted}},"Cliente"),e("div",{style:{fontWeight:700,fontSize:13}},f.cliente||"—")),
        e("div",null,e("div",{style:{fontSize:10,color:C.muted}},"Total"),e("div",{style:{fontWeight:800,color:C.pr,fontSize:14}},fmt(precioVenta))),
        e("div",null,e("div",{style:{fontSize:10,color:C.muted}},"Cuota"),e("div",{style:{fontWeight:800,color:C.green,fontSize:14}},fmt(valorCuota))),
        e("div",null,e("div",{style:{fontSize:10,color:C.muted}},"# Cuotas"),e("div",{style:{fontWeight:700,fontSize:13}},cuotasFinal+" "+((f.tipoCuota||"quincenal"))))
      ),
      payDates.length>0?e("div",null,
        e("div",{style:{maxHeight:300,overflowY:"auto",marginBottom:12}},
          e("table",{style:{width:"100%",borderCollapse:"collapse"}},
            e("thead",null,e("tr",null,e("th",{style:th},"#"),e("th",{style:th},"Fecha"),e("th",{style:th},"Valor"),e("th",{style:th},"Estado"))),
            e("tbody",null,payDates.map((d,i)=>{
              const over=new Date(d+"T12:00:00")<new Date();
              const paid=i<(+f.pagadas||0);
              return e("tr",{key:i,style:{background:i%2===0?C.w:"#FAFBFE"}},
                e("td",{style:td({textAlign:"center",fontWeight:700})},i+1),
                e("td",{style:td()},d),
                e("td",{style:td({fontWeight:600})},fmt(valorCuota)),
                e("td",{style:td()},paid?e(Badge,{type:"green"},"✓ Pagada"):over?e(Badge,{type:"red"},"Vencida"):e(Badge,{type:"blue"},"Pendiente"))
              );
            }))
          )
        ),
        e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}},
          e("button",{onClick:()=>printPlan({...f,precioVenta,valorCuota,cuotas:cuotasFinal}),style:{...btn("#F3F4F6",C.text,"11px"),borderRadius:12,justifyContent:"center"}},"🖨 PDF Acuerdo"),
          e("button",{onClick:handleSave,disabled:saving,style:{...btn(saving?"#9CA3AF":C.pr,"#fff","11px"),borderRadius:12,justifyContent:"center"}},saving?"Guardando...":isEdit?"Guardar cambios":"Registrar venta")
        )
      ):e("div",{style:{textAlign:"center",color:C.muted,padding:"28px 0",fontSize:13}},"Completa los datos en el paso 1")
    )
  );
}

// ── MODAL PRODUCTO con categorias dinamicas y subcategorias ──
function ModalProducto({prod,categorias,onSave,onClose}){
  const cats=categorias.length?categorias.map(c=>c.nombre):["General"];
  const[f,setF]=useState(prod?{...prod}:{categoria:cats[0]||"General",subcategoria:"",cuotaMax:6,cuotaVal:200000,costo:0,precio:0});
  const[saving,setSaving]=useState(false);
  const set=(k,v)=>setF(p=>({...p,[k]:v}));
  const margen=f.costo>0?((f.precio-f.costo)/f.costo*100).toFixed(1):0;
  const lbl={fontSize:11,fontWeight:700,color:C.muted,display:"block",marginBottom:4,textTransform:"uppercase"};

  // Subcategorias disponibles segun categoria seleccionada
  const catObj=categorias.find(c=>c.nombre===f.categoria);
  const subs=catObj?.subs||[];

  return e(Modal,{title:(prod?"Editar":"Agregar")+" Producto",onClose},
    e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}},
      e("div",null,e("label",{style:lbl},"CATEGORIA *"),
        e("select",{style:inp({marginBottom:0}),value:f.categoria,onChange:x=>{set("categoria",x.target.value);set("subcategoria","");}},
          cats.map(c=>e("option",{key:c,value:c},c))
        )
      ),
      e("div",null,e("label",{style:lbl},"SUB CATEGORIA"),
        subs.length>0
          ?e("select",{style:inp({marginBottom:0}),value:f.subcategoria||"",onChange:x=>set("subcategoria",x.target.value)},
              e("option",{value:""},"— Seleccionar —"),
              subs.map(s=>e("option",{key:s,value:s},s))
            )
          :e("input",{style:inp({marginBottom:0}),value:f.subcategoria||"",onChange:x=>set("subcategoria",x.target.value),placeholder:"Sub categoria"})
      )
    ),e("div",{style:{height:8}}),
    e("label",{style:lbl},"NOMBRE DEL PRODUCTO *"),
    e("input",{style:inp(),value:f.nombre||"",onChange:x=>set("nombre",x.target.value),placeholder:"Nombre completo"}),
    e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}},
      e("div",null,e("label",{style:lbl},"COSTO ($) *"),e("input",{style:inp({marginBottom:0}),type:"number",value:f.costo||"",onChange:x=>set("costo",+x.target.value)})),
      e("div",null,e("label",{style:lbl},"PRECIO VENTA ($) *"),e("input",{style:inp({marginBottom:0}),type:"number",value:f.precio||"",onChange:x=>set("precio",+x.target.value)}))
    ),
    (f.costo>0&&f.precio>0)&&e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10,marginTop:8,marginBottom:8}},
      e("div",{style:{background:C.sbg,borderRadius:10,padding:"10px 14px"}},e("div",{style:{fontSize:10,color:C.muted}},"MARGEN"),e("div",{style:{fontWeight:800,fontSize:15,color:C.green}},margen+"%")),
      e("div",{style:{background:C.sbg,borderRadius:10,padding:"10px 14px"}},e("div",{style:{fontSize:10,color:C.muted}},"GANANCIA"),e("div",{style:{fontWeight:800,fontSize:15,color:C.green}},fmt(f.precio-f.costo)))
    ),
    e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10,marginTop:4}},
      e("div",null,e("label",{style:lbl},"MAX CUOTAS"),e("input",{style:inp({marginBottom:0}),type:"number",value:f.cuotaMax||"",onChange:x=>set("cuotaMax",+x.target.value)})),
      e("div",null,e("label",{style:lbl},"CUOTA SUGERIDA ($)"),e("input",{style:inp({marginBottom:0}),type:"number",value:f.cuotaVal||"",onChange:x=>set("cuotaVal",+x.target.value)}))
    ),e("div",{style:{height:8}}),
    e("button",{onClick:async()=>{
      if(!f.nombre||!f.costo||!f.precio)return alert("Completa nombre, costo y precio");
      setSaving(true);await onSave(f);setSaving(false);onClose();
    },disabled:saving,style:{...btn(saving?"#9CA3AF":C.pr,"#fff","12px"),width:"100%",borderRadius:12,justifyContent:"center"}},saving?"Guardando...":(prod?"Guardar cambios":"Agregar producto"))
  );
}

// ── MODAL CATEGORIA (gestiona la categoria con sus subs) ──
function ModalCategoria({cat,onSave,onClose}){
  const[f,setF]=useState(cat?{...cat,subs:[...(cat.subs||[])]}:{nombre:"",subs:[]});
  const[newSub,setNewSub]=useState("");
  const[saving,setSaving]=useState(false);
  const lbl={fontSize:11,fontWeight:700,color:C.muted,display:"block",marginBottom:4,textTransform:"uppercase"};

  function addSub(){
    const s=String(newSub||"").trim();
    if(!s)return;
    if(f.subs.includes(s)){setNewSub("");return;}
    setF(p=>({...p,subs:[...p.subs,s]}));
    setNewSub("");
  }
  function delSub(s){setF(p=>({...p,subs:p.subs.filter(x=>x!==s)}));}

  return e(Modal,{title:(cat?"Editar":"Nueva")+" categoria",onClose},
    e("label",{style:lbl},"NOMBRE DE LA CATEGORIA *"),
    e("input",{style:inp(),value:f.nombre,onChange:x=>setF(p=>({...p,nombre:x.target.value})),placeholder:"Ej: Electrodomestico"}),
    e("label",{style:lbl},"SUBCATEGORIAS"),
    e("div",{style:{display:"flex",gap:6,marginBottom:8}},
      e("input",{style:inp({marginBottom:0}),value:newSub,onChange:x=>setNewSub(x.target.value),onKeyDown:x=>x.key==="Enter"&&(x.preventDefault(),addSub()),placeholder:"Ej: Nevera, Lavadora..."}),
      e("button",{onClick:addSub,style:{...btn(C.pr,"#fff","9px 14px"),borderRadius:10}},"+ Agregar")
    ),
    f.subs.length>0?e("div",{style:{display:"flex",flexWrap:"wrap",gap:6,marginBottom:14,padding:10,background:C.bg,borderRadius:10,border:`1px solid ${C.border}`}},
      f.subs.map(s=>e("span",{key:s,style:{display:"inline-flex",alignItems:"center",gap:6,background:C.w,border:`1px solid ${C.border}`,borderRadius:99,padding:"4px 10px",fontSize:12,fontWeight:600}},
        s,
        e("button",{onClick:()=>delSub(s),style:{background:"none",border:"none",color:C.red,cursor:"pointer",fontSize:14,padding:0,lineHeight:1}},"×")
      ))
    ):e("div",{style:{padding:14,background:C.bg,borderRadius:10,border:`1px dashed ${C.border}`,color:C.muted,fontSize:12,marginBottom:14,textAlign:"center"}},"Aun no hay subcategorias"),
    e("button",{onClick:async()=>{
      if(!String(f.nombre||"").trim())return alert("El nombre es obligatorio");
      setSaving(true);
      await onSave({...(cat?{id:cat.id}:{}),nombre:String(f.nombre).trim(),subs:f.subs});
      setSaving(false);onClose();
    },disabled:saving,style:{...btn(saving?"#9CA3AF":C.pr,"#fff","12px"),width:"100%",borderRadius:12,justifyContent:"center"}},saving?"Guardando...":(cat?"Guardar cambios":"Crear categoria"))
  );
}

// ── MODAL CLIENTE (crear / editar) ──
function ModalCliente({cliente,onSave,onClose}){
  const isEdit=!!cliente?.id;
  const[f,setF]=useState(cliente?{...cliente}:{nombre:"",tel:"",email:""});
  const[saving,setSaving]=useState(false);
  const lbl={fontSize:11,fontWeight:700,color:C.muted,display:"block",marginBottom:4,textTransform:"uppercase"};
  return e(Modal,{title:isEdit?"Editar cliente":"Nuevo cliente",onClose},
    e("label",{style:lbl},"NOMBRE *"),
    e("input",{style:inp(),placeholder:"Nombre completo",value:f.nombre||"",onChange:x=>setF(p=>({...p,nombre:x.target.value}))}),
    e("label",{style:lbl},"TELEFONO"),
    e("input",{style:inp(),placeholder:"Celular",value:f.tel||"",onChange:x=>setF(p=>({...p,tel:x.target.value}))}),
    e("label",{style:lbl},"EMAIL"),
    e("input",{style:inp({marginBottom:12}),type:"email",placeholder:"correo@ejemplo.com",value:f.email||"",onChange:x=>setF(p=>({...p,email:x.target.value}))}),
    e("button",{onClick:async()=>{
      if(!String(f.nombre||"").trim())return alert("El nombre es obligatorio");
      setSaving(true);
      await onSave({...(isEdit?{id:cliente.id}:{}),nombre:String(f.nombre).trim(),tel:f.tel||"",email:f.email||""});
      setSaving(false);onClose();
    },disabled:saving,style:{...btn(saving?"#9CA3AF":C.pr,"#fff","12px"),width:"100%",borderRadius:12,justifyContent:"center"}},saving?"Guardando...":(isEdit?"Guardar cambios":"Guardar Cliente"))
  );
}

// ── MODAL GASTO ──
function ModalGasto({gasto,onSave,onClose}){
  const isEdit=!!gasto?.id;
  const hoy=new Date().toISOString().slice(0,10);
  const[f,setF]=useState(gasto?{...gasto}:{fecha:hoy,categoria:"Reinversion",concepto:"",monto:0,notas:""});
  const[saving,setSaving]=useState(false);
  const set=(k,v)=>setF(p=>({...p,[k]:v}));
  const lbl={fontSize:11,fontWeight:700,color:C.muted,display:"block",marginBottom:4,textTransform:"uppercase"};
  const CATS_GASTO=["Reinversion","Pago vendedor","Operativo","Marketing","Logistica","Otro"];
  return e(Modal,{title:isEdit?"Editar gasto":"Nuevo gasto",onClose},
    e("div",{style:{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}},
      e("div",null,e("label",{style:lbl},"FECHA *"),e("input",{style:inp({marginBottom:0}),type:"date",value:f.fecha||hoy,onChange:x=>set("fecha",x.target.value)})),
      e("div",null,e("label",{style:lbl},"CATEGORIA *"),e("select",{style:inp({marginBottom:0}),value:f.categoria,onChange:x=>set("categoria",x.target.value)},CATS_GASTO.map(c=>e("option",{key:c,value:c},c))))
    ),e("div",{style:{height:8}}),
    e("label",{style:lbl},"CONCEPTO *"),
    e("input",{style:inp(),value:f.concepto||"",onChange:x=>set("concepto",x.target.value),placeholder:"Ej: Compra Nevera Hisense / Pago Pao Feb15"}),
    e("label",{style:lbl},"MONTO ($) *"),
    e("input",{style:inp(),type:"number",value:f.monto||"",onChange:x=>set("monto",+x.target.value),placeholder:"0"}),
    e("label",{style:lbl},"NOTAS"),
    e("input",{style:inp({marginBottom:12}),value:f.notas||"",onChange:x=>set("notas",x.target.value),placeholder:"Detalle opcional"}),
    e("button",{onClick:async()=>{
      if(!f.concepto||!f.monto||f.monto<=0)return alert("Concepto y monto son obligatorios");
      setSaving(true);
      await onSave({...(isEdit?{id:gasto.id}:{}),fecha:f.fecha||hoy,categoria:f.categoria,concepto:f.concepto.trim(),monto:+f.monto,notas:f.notas||""});
      setSaving(false);onClose();
    },disabled:saving,style:{...btn(saving?"#9CA3AF":C.pr,"#fff","12px"),width:"100%",borderRadius:12,justifyContent:"center"}},saving?"Guardando...":(isEdit?"Guardar cambios":"Registrar gasto"))
  );
}

function ModalUsuario({usuario,onSave,onClose}){
  const isEdit=!!usuario?.id;
  const[f,setF]=useState(usuario?{user:usuario.user||"",pass:"",nombre:usuario.nombre||"",rol:usuario.rol||"vendedor"}:{user:"",pass:"",nombre:"",rol:"vendedor"});
  const[saving,setSaving]=useState(false);
  const set=(k,v)=>setF(p=>({...p,[k]:v}));
  const lbl={fontSize:11,fontWeight:700,color:C.muted,display:"block",marginBottom:4,textTransform:"uppercase"};
  return e(Modal,{title:isEdit?"Editar usuario":"Nuevo usuario",onClose},
    e("label",{style:lbl},"USUARIO *"),
    e("input",{style:inp(),placeholder:"login unico",value:f.user,onChange:x=>set("user",x.target.value),autoComplete:"off"}),
    e("label",{style:lbl},isEdit?"NUEVA CONTRASENA (vacío = no cambiar)":"CONTRASENA *"),
    e("input",{style:inp(),type:"password",placeholder:isEdit?"Dejar vacio para mantener":"Minimo 4 caracteres",value:f.pass,onChange:x=>set("pass",x.target.value)}),
    e("label",{style:lbl},"NOMBRE *"),
    e("input",{style:inp(),placeholder:"Nombre completo",value:f.nombre,onChange:x=>set("nombre",x.target.value)}),
    e("label",{style:lbl},"ROL"),
    e("select",{style:inp(),value:f.rol,onChange:x=>set("rol",x.target.value)},e("option",{value:"admin"},"Administrador"),e("option",{value:"vendedor"},"Vendedor (solo ventas)")),
    e("div",{style:{height:8}}),
    e("button",{onClick:async()=>{
      if(!String(f.user||"").trim()||!String(f.nombre||"").trim())return alert("Usuario y nombre son obligatorios");
      if(!isEdit&&(!f.pass||String(f.pass).length<4))return alert("Define una contrasena de al menos 4 caracteres");
      setSaving(true);
      if(isEdit)await onSave({id:usuario.id,user:String(f.user).trim(),nombre:String(f.nombre).trim(),rol:f.rol,pass:f.pass});
      else await onSave({user:String(f.user).trim(),pass:String(f.pass),nombre:String(f.nombre).trim(),rol:f.rol});
      setSaving(false);onClose();
    },disabled:saving,style:{...btn(saving?"#9CA3AF":C.pr,"#fff","12px"),width:"100%",borderRadius:12,justifyContent:"center"}},saving?"Guardando...":isEdit?"Guardar cambios":"Crear usuario")
  );
}

const NAV_A=[{id:"Dashboard",icon:"⊞"},{id:"Catalogo",icon:"◫"},{id:"Ventas",icon:"◈"},{id:"Clientes",icon:"◎"},{id:"Gastos",icon:"💸"},{id:"Categorias",icon:"🏷"},{id:"Usuarios",icon:"⚙"}];
const NAV_V=[{id:"Ventas",icon:"◈"}];

function App(){
  const[auth,setAuth]=useState(null);
  const[tab,setTab]=useState("Dashboard");
  const[modal,setModal]=useState(null);
  const[search,setSearch]=useState("");
  const[catF,setCatF]=useState("Todos");
  const[sideOpen,setSideOpen]=useState(false);
  const fb=useFirestore();
  const{catalogo,ventas,clientes,usuarios,categorias,gastos,loading,
    addProd,updProd,delProd,addVenta,updVenta,delVenta,setPagadas,
    addCliente,updCliente,delCliente,addUsuario,updUsuario,delUsuario,
    addCategoria,updCategoria,delCategoria,addGasto,updGasto,delGasto}=fb;

  const close=()=>setModal(null);
  const isA=auth?.rol==="admin";
  const NAV=isA?NAV_A:NAV_V;
  const isMob=window.innerWidth<640;

  const ventasVista=useMemo(()=>{
    if(!auth)return[];
    if(isA)return ventas;
    return ventas.filter(v=>(v.vendedor||"")===auth.nombre);
  },[ventas,auth,isA]);

  const stats=useMemo(()=>{
    const src=ventasVista;
    const tv=src.reduce((s,v)=>s+(v.precioVenta||0)*v.cantidad,0);
    const tc=src.reduce((s,v)=>s+(v.valorCuota||0)*v.pagadas,0);
    const inv=src.reduce((s,v)=>s+(v.costo||0)*(v.cantidad||1),0);
    const gan=src.reduce((s,v)=>s+((v.precioVenta||0)-(v.costo||0))*v.cantidad,0);
    const gastosTotal=isA?gastos.reduce((s,g)=>s+(g.monto||0),0):0;
    const utilidadNeta=gan-gastosTotal;
    return{tv,tc,pend:tv-tc,inv,gan,gastosTotal,utilidadNeta};
  },[ventasVista,gastos,isA]);

  const cats=["Todos",...new Set(catalogo.map(p=>p.categoria))];
  const catFil=catalogo.filter(p=>(catF==="Todos"||p.categoria===catF)&&(p.nombre||"").toLowerCase().includes(search.toLowerCase()));

  function getNPD(v){
    if(v.pagadas>=v.cuotas)return null;
    const d=getPayDates(v.fechaInicio||v.fecha,v.cuotas,v.tipoCuota||"quincenal",v.diaCuota||15);
    return d[v.pagadas]||null;
  }
  function isOD(v){const d=getNPD(v);if(!d)return false;return new Date(d+"T12:00:00")<new Date();}

  if(!auth){
    if(loading)return e("div",{style:{minHeight:"100vh",display:"flex",alignItems:"center",justifyContent:"center",background:C.bg,flexDirection:"column",gap:16}},
      e("div",{style:{width:40,height:40,background:C.pr,borderRadius:10,display:"flex",alignItems:"center",justifyContent:"center",fontSize:20,fontWeight:900,color:"#fff"}},"C"),
      e("div",{style:{fontSize:14,color:C.muted}},"Cargando usuarios...")
    );
    return e(Login,{usuarios,onLogin:u=>{setAuth(u);setTab(u.rol==="admin"?"Dashboard":"Ventas");}});
  }

  if(loading)return e("div",{style:{minHeight:"100vh",display:"flex",alignItems:"center",justifyContent:"center",background:C.bg,flexDirection:"column",gap:16}},
    e("div",{style:{width:40,height:40,background:C.pr,borderRadius:10,display:"flex",alignItems:"center",justifyContent:"center",fontSize:20,fontWeight:900,color:"#fff"}},"C"),
    e("div",{style:{fontSize:14,color:C.muted}},"Conectando con Firebase...")
  );

  const SW=200;
  const sidebarContent=e("div",{style:{display:"flex",flexDirection:"column",height:"100%"}},
    e("div",{style:{padding:"20px 16px",borderBottom:"1px solid #151C30"}},
      e("div",{style:{display:"flex",alignItems:"center",gap:10}},
        e("div",{style:{width:28,height:28,background:C.pr,borderRadius:7,display:"flex",alignItems:"center",justifyContent:"center",fontSize:13,fontWeight:900,color:"#fff"}},"C"),
        e("div",null,e("div",{style:{color:"#fff",fontWeight:800,fontSize:14}},"Cobas"),e("div",{style:{color:"#3B4A6B",fontSize:10}},"CRM · Firebase"))
      )
    ),
    e("nav",{style:{flex:1,padding:"10px 8px",overflowY:"auto"}},
      NAV.map(n=>e("button",{key:n.id,onClick:()=>{setTab(n.id);setSideOpen(false);},style:{display:"flex",alignItems:"center",gap:10,width:"100%",padding:"10px 12px",borderRadius:10,marginBottom:2,background:tab===n.id?C.blbg:"transparent",border:"none",cursor:"pointer",color:tab===n.id?C.pr:"#6B7A9C",fontWeight:tab===n.id?700:400,fontSize:14,textAlign:"left"}},n.icon," ",n.id))
    ),
    e("div",{style:{padding:"10px 12px",borderTop:"1px solid #151C30"}},
      e("div",{style:{display:"flex",alignItems:"center",gap:8,marginBottom:8}},
        e("div",{style:{width:26,height:26,background:C.pr,borderRadius:99,display:"flex",alignItems:"center",justifyContent:"center",color:"#fff",fontWeight:700,fontSize:11}},auth.nombre[0]),
        e("div",null,e("div",{style:{color:"#fff",fontSize:12,fontWeight:600}},auth.nombre),e("div",{style:{color:"#3B4A6B",fontSize:10}},auth.rol))
      ),
      e("button",{onClick:()=>setAuth(null),style:{...btn("#151C30","#6B7A9C","6px 10px"),width:"100%",fontSize:11,borderRadius:8,justifyContent:"center"}},"Salir")
    )
  );

  const modalLayer=[
    modal?.type==="addUser"&&e(ModalUsuario,{usuario:null,onSave:addUsuario,onClose:close}),
    modal?.type==="editUser"&&e(ModalUsuario,{usuario:modal.data,onSave:updUsuario,onClose:close}),
    modal?.type==="addVenta"&&e(ModalVenta,{venta:null,catalogo,clientes,categorias,auth,onSave:addVenta,onClose:close}),
    modal?.type==="editVenta"&&e(ModalVenta,{venta:modal.data,catalogo,clientes,categorias,auth,onSave:updVenta,onClose:close}),
    modal?.type==="addProd"&&e(ModalProducto,{prod:null,categorias,onSave:addProd,onClose:close}),
    modal?.type==="editProd"&&e(ModalProducto,{prod:modal.data,categorias,onSave:updProd,onClose:close}),
    modal?.type==="addCli"&&e(ModalCliente,{cliente:null,onSave:async c=>{await addCliente(c);},onClose:close}),
    modal?.type==="editCli"&&e(ModalCliente,{cliente:modal.data,onSave:async c=>{await updCliente(c);},onClose:close}),
    modal?.type==="addCat"&&e(ModalCategoria,{cat:null,onSave:async c=>{await addCategoria(c);},onClose:close}),
    modal?.type==="editCat"&&e(ModalCategoria,{cat:modal.data,onSave:async c=>{await updCategoria(c);},onClose:close}),
    modal?.type==="addGasto"&&e(ModalGasto,{gasto:null,onSave:async g=>{await addGasto(g);},onClose:close}),
    modal?.type==="editGasto"&&e(ModalGasto,{gasto:modal.data,onSave:async g=>{await updGasto(g);},onClose:close})
  ].filter(Boolean);

  const layerOverlay=isMob&&sideOpen&&e("div",{onClick:()=>setSideOpen(false),style:{position:"fixed",inset:0,background:"rgba(0,0,0,0.5)",zIndex:99}});
  const layerSidebar=e("div",{style:{width:SW,flexShrink:0,background:C.sb,position:"fixed",top:0,left:isMob?sideOpen?0:-SW:0,height:"100vh",zIndex:100,transition:"left .25s",display:"flex",flexDirection:"column"}},sidebarContent);
  const layerMain=e("div",{style:{marginLeft:isMob?0:SW,flex:1,minWidth:0}},
      e("div",{style:{background:C.w,borderBottom:`1px solid ${C.border}`,padding:"12px 16px",display:"flex",alignItems:"center",justifyContent:"space-between",position:"sticky",top:0,zIndex:50}},
        e("div",{style:{display:"flex",alignItems:"center",gap:10}},
          isMob&&e("button",{onClick:()=>setSideOpen(!sideOpen),style:{background:"none",border:"none",cursor:"pointer",fontSize:20,color:C.text,padding:4}},"☰"),
          e("div",null,e("h1",{style:{margin:0,fontSize:16,fontWeight:800,color:C.text}},tab),e("p",{style:{margin:0,fontSize:10,color:C.muted}},new Date().toLocaleDateString("es-CO",{weekday:"long",day:"2-digit",month:"long"})))
        ),
        e("div",{style:{display:"flex",alignItems:"center",gap:8}},
          e("div",{style:{fontSize:10,color:C.green,fontWeight:600,display:"flex",alignItems:"center",gap:4}},e("div",{style:{width:6,height:6,background:C.green,borderRadius:"50%"}}),"Firebase"),
          e("div",{style:{width:30,height:30,background:C.pr,borderRadius:99,display:"flex",alignItems:"center",justifyContent:"center",color:"#fff",fontWeight:800,fontSize:12}},auth.nombre[0])
        )
      ),

      e("div",{style:{padding:"14px"}},

        // ── DASHBOARD ──
        tab==="Dashboard"&&e("div",null,
          // Tarjetas KPI
          e("div",{style:{display:"grid",gridTemplateColumns:"repeat(auto-fit,minmax(140px,1fr))",gap:10,marginBottom:14}},
            [
              {l:"Facturado",v:fmt(stats.tv),s:`${ventasVista.length} ventas`,ac:C.pr},
              {l:"Inversion (Costo)",v:fmt(stats.inv),s:"Capital invertido",ac:C.orange},
              {l:"Cobrado",v:fmt(stats.tc),s:"Cuotas pagadas",ac:C.green},
              {l:"Por Cobrar",v:fmt(stats.pend),s:"Cartera",ac:C.yellow},
              {l:"Ganancia Bruta",v:fmt(stats.gan),s:"Precio−Costo",ac:C.purple},
              isA&&{l:"Gastos",v:fmt(stats.gastosTotal),s:`${gastos.length} registros`,ac:C.red},
              isA&&{l:"Utilidad Neta",v:fmt(stats.utilidadNeta),s:"Ganancia−Gastos",ac:stats.utilidadNeta>=0?C.green:C.red},
            ].filter(Boolean).map(({l,v,s,ac})=>e("div",{key:l,style:{background:C.w,border:`1px solid ${C.border}`,borderRadius:12,padding:"12px 14px",borderLeft:`4px solid ${ac}`}},
              e("div",{style:{fontSize:10,fontWeight:700,color:C.muted,textTransform:"uppercase",marginBottom:3}},l),
              e("div",{style:{fontSize:16,fontWeight:900,color:C.text,letterSpacing:"-0.5px",marginBottom:1}},v),
              e("div",{style:{fontSize:10,color:C.muted}},s)
            ))
          ),
          e("div",{style:{background:C.w,borderRadius:12,border:`1px solid ${C.border}`,overflow:"hidden",marginBottom:12}},
            e("div",{style:{padding:"11px 14px",borderBottom:`1px solid ${C.border}`,display:"flex",justifyContent:"space-between",alignItems:"center"}},
              e("div",{style:{fontWeight:700,fontSize:14}},"Estado de Cuotas"),
              e("span",{style:{fontSize:11,color:C.muted}},ventasVista.length+" ventas activas")
            ),
            e("div",{style:{overflowX:"auto"}},
              e("table",{style:{width:"100%",borderCollapse:"collapse",minWidth:720}},
                e("thead",null,e("tr",null,["Codigo","Cliente","Producto","Total","Inicio","Cobrado","Cuotas","Progreso","Prox Pago","Estado","Ajustar"].map(h=>e("th",{key:h,style:th},h)))),
                e("tbody",null,ventasVista.map((v,i)=>{
                  const prog=v.cuotas?(v.pagadas/v.cuotas*100).toFixed(0):0;
                  const done=v.pagadas>=v.cuotas;
                  const cobrado=(v.valorCuota||0)*v.pagadas;
                  const nd=getNPD(v);const over=isOD(v);
                  const fi=v.fechaInicio||v.fecha||"—";
                  return e("tr",{key:v.id,style:{background:over&&!done?"#FFF5F5":i%2===0?C.w:"#FAFBFE"}},
                    e("td",{style:td({fontSize:11,fontWeight:700,color:C.pr})},ventaCodigoDisplay(v)),
                    e("td",{style:td({fontWeight:600})},e("div",null,v.cliente),e("div",{style:{fontSize:10,color:C.muted}},v.vendedor)),
                    e("td",{style:td({color:C.muted,maxWidth:130,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap",fontSize:12})},v.producto),
                    e("td",{style:td({fontWeight:600,fontSize:12})},fmt(v.precioVenta)),
                    e("td",{style:td({fontSize:11,color:C.muted})},fi),
                    e("td",{style:td({color:C.green,fontWeight:600,fontSize:12})},fmt(cobrado)),
                    e("td",{style:td()},e(Badge,{type:done?"green":over?"red":"blue"},v.pagadas+"/"+v.cuotas)),
                    e("td",{style:td()},e("div",{style:{display:"flex",alignItems:"center",gap:5}},e("div",{style:{flex:1,background:C.border,borderRadius:99,height:5,minWidth:40}},e("div",{style:{width:prog+"%",background:done?C.green:over?C.red:C.pr,height:5,borderRadius:99}})),e("span",{style:{fontSize:9,color:C.muted,fontWeight:600,whiteSpace:"nowrap"}},prog+"%"))),
                    e("td",{style:td()},done?e(Badge,{type:"green"},"Pagado"):e("span",{style:{fontSize:11,color:over?C.red:C.muted,fontWeight:over?700:400}},(nd||"—")+(over?" ⚠":""))),
                    e("td",{style:td()},e(Badge,{type:done?"green":v.pagadas>0?"yellow":"red"},done?"Pagado":v.pagadas>0?"En curso":"Pendiente")),
                    e("td",{style:td()},e("div",{style:{display:"flex",gap:3,flexWrap:"wrap"}},
                      e("button",{disabled:done,onClick:()=>setPagadas(v.id,v.pagadas+1,v.cuotas),style:{...btn(done?"#E5E7EB":C.pr,done?"#9CA3AF":"#fff","4px 8px"),borderRadius:7,fontSize:13,opacity:done?0.5:1}},"+"),
                      e("button",{disabled:v.pagadas<=0,onClick:()=>setPagadas(v.id,v.pagadas-1,v.cuotas),style:{...btn(v.pagadas<=0?"#E5E7EB":C.dbg,v.pagadas<=0?"#9CA3AF":C.red,"4px 8px"),borderRadius:7,fontSize:13,opacity:v.pagadas<=0?0.5:1}},"-"),
                      e("button",{onClick:()=>setModal({type:"editVenta",data:v}),style:{...btn("#F3F4F6",C.text,"4px 8px"),borderRadius:7,fontSize:10}},"✏"),
                      e("button",{onClick:()=>printPlan(v),style:{...btn("#F3F4F6",C.text,"4px 8px"),borderRadius:7,fontSize:10}},"PDF")
                    ))
                  );
                }))
              )
            )
          ),
          e("div",{style:{background:C.w,borderRadius:12,border:`1px solid ${C.border}`,overflow:"hidden"}},
            e("div",{style:{padding:"11px 14px",borderBottom:`1px solid ${C.border}`}},e("div",{style:{fontWeight:700,fontSize:14}},"Proximos Pagos")),
            e("div",{style:{padding:12,display:"flex",flexWrap:"wrap",gap:10}},
              ventasVista.filter(v=>v.pagadas<v.cuotas).map(v=>{
                const allD=getPayDates(v.fechaInicio||v.fecha,v.cuotas,v.tipoCuota||"quincenal",v.diaCuota||15);
                const pendD=allD.slice(v.pagadas);
                const today2=new Date();
                return e("div",{key:v.id,style:{flex:"1 1 240px",background:C.bg,borderRadius:10,padding:11,border:`1px solid ${C.border}`}},
                  e("div",{style:{display:"flex",justifyContent:"space-between",marginBottom:7}},
                    e("div",null,e("div",{style:{fontSize:10,color:C.pr,fontWeight:700,marginBottom:2}},ventaCodigoDisplay(v)),e("div",{style:{fontWeight:700,fontSize:13}},v.cliente),e("div",{style:{fontSize:10,color:C.muted}},v.tipoCuota+" · Dia "+(v.diaCuota||15)+" · "+fmt(v.valorCuota))),
                    e(Badge,{type:v.tipoCuota==="mensual"?"purple":"blue"},v.tipoCuota)
                  ),
                  e("div",{style:{display:"flex",flexWrap:"wrap",gap:4}},
                    pendD.map((d,i)=>{
                      const over=new Date(d+"T12:00:00")<today2;const isN=i===0;
                      return e("div",{key:i,style:{background:over?"#FEF2F2":isN?C.blbg:C.w,border:`1.5px solid ${over?C.red:isN?C.pr:C.border}`,borderRadius:7,padding:"4px 7px",textAlign:"center",minWidth:72}},
                        e("div",{style:{fontSize:9,fontWeight:700,color:over?C.red:isN?C.pr:C.muted}},d),
                        e("div",{style:{fontSize:11,fontWeight:700,color:over?C.red:C.text}},fmt(v.valorCuota)),
                        isN&&e("div",{style:{fontSize:8,color:C.pr,fontWeight:700}},"PROX"),
                        over&&e("div",{style:{fontSize:8,color:C.red,fontWeight:700}},"VENCIDA")
                      );
                    })
                  ),
                  e("div",{style:{marginTop:5,fontSize:10,color:C.muted}},(v.cuotas-v.pagadas)+" pend. · "+fmt((v.valorCuota||0)*(v.cuotas-v.pagadas)))
                );
              })
            )
          )
        ),

        // ── CATALOGO ──
        tab==="Catalogo"&&e("div",null,
          e("div",{style:{display:"flex",gap:7,flexWrap:"wrap",marginBottom:11,alignItems:"center"}},
            e("input",{style:{...inp({marginBottom:0}),flex:"1 1 150px",maxWidth:200},placeholder:"Buscar...",value:search,onChange:x=>setSearch(x.target.value)}),
            e("div",{style:{display:"flex",gap:4,flexWrap:"wrap",flex:2}},cats.map(c=>e("button",{key:c,onClick:()=>setCatF(c),style:{...btn(catF===c?C.pr:"#F3F4F6",catF===c?"#fff":C.muted,"4px 9px"),borderRadius:7,fontSize:11}},c))),
            e("div",{style:{display:"flex",gap:6}},
              e("button",{onClick:()=>{const rows=[["Nombre","Categoria","SubCategoria","Costo","Precio","Margen%","Ganancia","MaxCuota","CuotaSug"]];catalogo.forEach(p=>rows.push([p.nombre,p.categoria,p.subcategoria||"",p.costo,p.precio,((p.precio-p.costo)/p.costo*100).toFixed(1),p.precio-p.costo,p.cuotaMax||"",p.cuotaVal||""]));exportCSV(rows,"cobas_catalogo.csv");},style:btn(C.sbg,C.green,"6px 11px")},"⬇ CSV"),
              isA&&e("button",{onClick:()=>setModal({type:"addProd"}),style:btn(C.pr,"#fff","6px 11px")},"+ Agregar")
            )
          ),
          e("div",{style:{background:C.w,borderRadius:12,border:`1px solid ${C.border}`,overflow:"hidden"}},
            e("div",{style:{overflowX:"auto"}},
              e("table",{style:{width:"100%",borderCollapse:"collapse",minWidth:560}},
                e("thead",null,e("tr",null,["Producto","Categoria","SubCategoria","Costo","Precio","Margen","Ganancia","MaxCuota","CuotaSug",""].map(h=>e("th",{key:h,style:th},h)))),
                e("tbody",null,catFil.map((p,i)=>e("tr",{key:p.id,style:{background:i%2===0?C.w:"#FAFBFE"}},
                  e("td",{style:td({fontWeight:600,maxWidth:170,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap",fontSize:12})},p.nombre),
                  e("td",{style:td()},e(Badge,{type:"blue"},p.categoria||"—")),
                  e("td",{style:td({fontSize:11,color:C.muted})},p.subcategoria||"—"),
                  e("td",{style:td({fontSize:12})},fmt(p.costo)),
                  e("td",{style:td({fontWeight:600,fontSize:12})},fmt(p.precio)),
                  e("td",{style:td()},e(Badge,{type:"lime"},pct(p.precio,p.costo))),
                  e("td",{style:td({color:C.green,fontWeight:600,fontSize:12})},fmt(p.precio-p.costo)),
                  e("td",{style:td({fontSize:12})},p.cuotaMax||"—"),
                  e("td",{style:td({fontSize:12})},p.cuotaVal?fmt(p.cuotaVal):"—"),
                  e("td",{style:td()},e("div",{style:{display:"flex",gap:4}},
                    isA&&e("button",{onClick:()=>setModal({type:"editProd",data:p}),style:{...btn("#F3F4F6",C.text,"3px 7px"),borderRadius:7,fontSize:11}},"✏"),
                    isA&&e("button",{onClick:async()=>{if(confirm("¿Eliminar producto?"))await delProd(p.id);},style:{...btn(C.dbg,C.red,"3px 7px"),borderRadius:7,fontSize:11}},"✕")
                  ))
                )))
              )
            )
          )
        ),

        // ── VENTAS ──
        tab==="Ventas"&&e("div",null,
          e("div",{style:{display:"flex",justifyContent:"flex-end",gap:7,marginBottom:11,flexWrap:"wrap"}},
            e("button",{onClick:()=>{const rows=[["Codigo","Fecha","Inicio","Cliente","Tel","Producto","Precio","Costo","Ganancia","Vendedor","Tipo","Dia","Cuotas","Pagadas","ValCuota","Cobrado","Pendiente","Estado"]];ventasVista.forEach(v=>{const co=(v.valorCuota||0)*v.pagadas;rows.push([ventaCodigoDisplay(v),v.fecha,v.fechaInicio||v.fecha||"",v.cliente,v.telefono||"",v.producto,v.precioVenta,v.costo||0,(v.precioVenta-(v.costo||0)),v.vendedor,v.tipoCuota,v.diaCuota||15,v.cuotas,v.pagadas,v.valorCuota,co,v.precioVenta-co,v.pagadas>=v.cuotas?"Pagado":v.pagadas>0?"En curso":"Pendiente"]);});exportCSV(rows,"cobas_ventas.csv");},style:btn(C.sbg,C.green,"6px 11px")},"⬇ CSV"),
            e("button",{onClick:()=>setModal({type:"addVenta"}),style:btn(C.pr,"#fff","6px 11px")},"+ Nueva Venta")
          ),
          e("div",{style:{background:C.w,borderRadius:12,border:`1px solid ${C.border}`,overflow:"hidden"}},
            e("div",{style:{overflowX:"auto"}},
              e("table",{style:{width:"100%",borderCollapse:"collapse",minWidth:680}},
                e("thead",null,e("tr",null,["Codigo","Fecha","Inicio","Cliente","Producto","Precio","Cuota","Tipo","Cuotas","Prox Pago","Estado",""].map(h=>e("th",{key:h,style:th},h)))),
                e("tbody",null,ventasVista.map((v,i)=>{
                  const done=v.pagadas>=v.cuotas;const over=isOD(v);const nd=getNPD(v);
                  return e("tr",{key:v.id,style:{background:over&&!done?"#FFF5F5":i%2===0?C.w:"#FAFBFE"}},
                    e("td",{style:td({fontSize:11,fontWeight:700,color:C.pr})},ventaCodigoDisplay(v)),
                    e("td",{style:td({color:C.muted,fontSize:11})},v.fecha),
                    e("td",{style:td({color:C.muted,fontSize:11})},v.fechaInicio||v.fecha||"—"),
                    e("td",{style:td({fontWeight:600,fontSize:12})},v.cliente),
                    e("td",{style:td({color:C.muted,maxWidth:130,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap",fontSize:11})},v.producto),
                    e("td",{style:td({fontWeight:600,fontSize:12})},fmt(v.precioVenta)),
                    e("td",{style:td({color:C.green,fontWeight:600,fontSize:12})},fmt(v.valorCuota)),
                    e("td",{style:td()},e(Badge,{type:v.tipoCuota==="mensual"?"purple":"blue"},v.tipoCuota)),
                    e("td",{style:td()},e(Badge,{type:done?"green":over?"red":"blue"},v.pagadas+"/"+v.cuotas)),
                    e("td",{style:td()},e("span",{style:{fontSize:11,color:over&&!done?C.red:C.muted,fontWeight:over&&!done?700:400}},done?"✓":(nd||"—")+(over&&!done?" ⚠":""))),
                    e("td",{style:td()},e(Badge,{type:done?"green":v.pagadas>0?"yellow":"red"},done?"Pagado":v.pagadas>0?"En curso":"Pendiente")),
                    e("td",{style:td()},e("div",{style:{display:"flex",gap:3}},
                      e("button",{onClick:()=>setModal({type:"editVenta",data:v}),style:{...btn("#F3F4F6",C.text,"3px 7px"),borderRadius:7,fontSize:10}},"✏"),
                      e("button",{onClick:()=>printPlan(v),style:{...btn("#F3F4F6",C.text,"3px 7px"),borderRadius:7,fontSize:10}},"PDF"),
                      isA&&e("button",{onClick:async()=>{if(confirm("¿Eliminar venta?"))await delVenta(v.id);},style:{...btn(C.dbg,C.red,"3px 7px"),borderRadius:7,fontSize:10}},"✕")
                    ))
                  );
                }))
              )
            )
          )
        ),

        // ── CLIENTES (con editar) ──
        tab==="Clientes"&&isA&&e("div",null,
          e("div",{style:{display:"flex",justifyContent:"flex-end",marginBottom:11}},e("button",{onClick:()=>setModal({type:"addCli"}),style:btn(C.pr,"#fff","6px 11px")},"+ Nuevo Cliente")),
          e("div",{style:{background:C.w,borderRadius:12,border:`1px solid ${C.border}`,overflow:"hidden"}},
            e("div",{style:{overflowX:"auto"}},
              e("table",{style:{width:"100%",borderCollapse:"collapse",minWidth:430}},
                e("thead",null,e("tr",null,["Nombre","Telefono","Email","Compras","Total",""].map(h=>e("th",{key:h,style:th},h)))),
                e("tbody",null,clientes.map((c,i)=>{
                  const comp=ventas.filter(v=>v.cliente===c.nombre);
                  const total=comp.reduce((s,v)=>s+(v.precioVenta||0),0);
                  return e("tr",{key:c.id,style:{background:i%2===0?C.w:"#FAFBFE"}},
                    e("td",{style:td({fontWeight:600})},c.nombre),
                    e("td",{style:td()},c.tel||"—"),
                    e("td",{style:td()},c.email||"—"),
                    e("td",{style:td()},e(Badge,{type:"purple"},comp.length)),
                    e("td",{style:td({color:C.green,fontWeight:600})},fmt(total)),
                    e("td",{style:td()},e("div",{style:{display:"flex",gap:4}},
                      e("button",{onClick:()=>setModal({type:"editCli",data:c}),style:{...btn("#F3F4F6",C.text,"3px 7px"),borderRadius:7,fontSize:11}},"Editar"),
                      e("button",{onClick:async()=>{if(confirm("¿Eliminar?"))await delCliente(c.id);},style:{...btn(C.dbg,C.red,"3px 7px"),borderRadius:7,fontSize:11}},"Eliminar")
                    ))
                  );
                }))
              )
            )
          )
        ),

        // ── GASTOS ──
        tab==="Gastos"&&isA&&e("div",null,
          e("div",{style:{display:"grid",gridTemplateColumns:"repeat(auto-fit,minmax(160px,1fr))",gap:10,marginBottom:14}},
            [
              {l:"Total Gastos",v:fmt(stats.gastosTotal),s:`${gastos.length} registros`,ac:C.red},
              {l:"Ganancia Bruta",v:fmt(stats.gan),s:"De ventas",ac:C.purple},
              {l:"Utilidad Neta",v:fmt(stats.utilidadNeta),s:"Ganancia − Gastos",ac:stats.utilidadNeta>=0?C.green:C.red},
            ].map(({l,v,s,ac})=>e("div",{key:l,style:{background:C.w,border:`1px solid ${C.border}`,borderRadius:12,padding:"12px 14px",borderLeft:`4px solid ${ac}`}},
              e("div",{style:{fontSize:10,fontWeight:700,color:C.muted,textTransform:"uppercase",marginBottom:3}},l),
              e("div",{style:{fontSize:17,fontWeight:900,color:C.text,letterSpacing:"-0.5px",marginBottom:1}},v),
              e("div",{style:{fontSize:10,color:C.muted}},s)
            ))
          ),
          e("div",{style:{display:"flex",justifyContent:"flex-end",gap:7,marginBottom:11}},
            e("button",{onClick:()=>{const rows=[["Fecha","Categoria","Concepto","Monto","Notas"]];gastos.forEach(g=>rows.push([g.fecha,g.categoria,g.concepto,g.monto,g.notas||""]));exportCSV(rows,"cobas_gastos.csv");},style:btn(C.sbg,C.green,"6px 11px")},"⬇ CSV"),
            e("button",{onClick:()=>setModal({type:"addGasto"}),style:btn(C.pr,"#fff","6px 11px")},"+ Nuevo Gasto")
          ),
          e("div",{style:{background:C.w,borderRadius:12,border:`1px solid ${C.border}`,overflow:"hidden"}},
            e("div",{style:{overflowX:"auto"}},
              e("table",{style:{width:"100%",borderCollapse:"collapse",minWidth:560}},
                e("thead",null,e("tr",null,["Fecha","Categoria","Concepto","Notas","Monto",""].map(h=>e("th",{key:h,style:th},h)))),
                e("tbody",null,gastos.length===0
                  ?e("tr",null,e("td",{colSpan:6,style:td({textAlign:"center",color:C.muted,padding:24})},"Aun no hay gastos registrados"))
                  :gastos.slice().sort((a,b)=>(b.fecha||"").localeCompare(a.fecha||"")).map((g,i)=>e("tr",{key:g.id,style:{background:i%2===0?C.w:"#FAFBFE"}},
                    e("td",{style:td({fontSize:12,color:C.muted})},g.fecha||"—"),
                    e("td",{style:td()},e(Badge,{type:g.categoria==="Reinversion"?"blue":g.categoria==="Pago vendedor"?"purple":g.categoria==="Marketing"?"orange":g.categoria==="Operativo"?"yellow":"gray"},g.categoria)),
                    e("td",{style:td({fontWeight:600})},g.concepto),
                    e("td",{style:td({color:C.muted,fontSize:11,maxWidth:180,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap"})},g.notas||"—"),
                    e("td",{style:td({color:C.red,fontWeight:700})},fmt(g.monto)),
                    e("td",{style:td()},e("div",{style:{display:"flex",gap:4}},
                      e("button",{onClick:()=>setModal({type:"editGasto",data:g}),style:{...btn("#F3F4F6",C.text,"3px 7px"),borderRadius:7,fontSize:11}},"Editar"),
                      e("button",{onClick:async()=>{if(confirm("¿Eliminar gasto?"))await delGasto(g.id);},style:{...btn(C.dbg,C.red,"3px 7px"),borderRadius:7,fontSize:11}},"Eliminar")
                    ))
                  ))
                )
              )
            )
          )
        ),

        // ── CATEGORIAS ──
        tab==="Categorias"&&isA&&e("div",null,
          e("div",{style:{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:11,flexWrap:"wrap",gap:8}},
            e("div",{style:{fontSize:12,color:C.muted}},"Gestiona las categorias y subcategorias del catalogo"),
            e("button",{onClick:()=>setModal({type:"addCat"}),style:btn(C.pr,"#fff","6px 11px")},"+ Nueva Categoria")
          ),
          e("div",{style:{display:"grid",gridTemplateColumns:"repeat(auto-fill,minmax(260px,1fr))",gap:12}},
            categorias.length===0
              ?e("div",{style:{padding:24,background:C.w,borderRadius:12,border:`1px dashed ${C.border}`,textAlign:"center",color:C.muted,gridColumn:"1/-1"}},"Aun no hay categorias")
              :categorias.map(c=>{
                const usadaEn=catalogo.filter(p=>p.categoria===c.nombre).length;
                return e("div",{key:c.id,style:{background:C.w,border:`1px solid ${C.border}`,borderRadius:12,padding:14}},
                  e("div",{style:{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:10}},
                    e("div",null,
                      e("div",{style:{fontWeight:700,fontSize:14,marginBottom:2}},c.nombre),
                      e("div",{style:{fontSize:11,color:C.muted}},(c.subs?.length||0)+" subcategorias · "+usadaEn+" productos")
                    ),
                    e("div",{style:{display:"flex",gap:4}},
                      e("button",{onClick:()=>setModal({type:"editCat",data:c}),style:{...btn("#F3F4F6",C.text,"3px 8px"),borderRadius:7,fontSize:11}},"Editar"),
                      e("button",{onClick:async()=>{
                        if(usadaEn>0){alert("Esta categoria tiene "+usadaEn+" productos asociados. Reasignalos antes de eliminar.");return;}
                        if(confirm("¿Eliminar categoria "+c.nombre+"?"))await delCategoria(c.id);
                      },style:{...btn(C.dbg,C.red,"3px 8px"),borderRadius:7,fontSize:11}},"✕")
                    )
                  ),
                  e("div",{style:{display:"flex",flexWrap:"wrap",gap:5}},
                    (c.subs||[]).length>0
                      ?c.subs.map(s=>e("span",{key:s,style:{background:C.blbg,color:C.bltext,padding:"3px 9px",borderRadius:99,fontSize:11,fontWeight:600}},s))
                      :e("span",{style:{fontSize:11,color:C.muted,fontStyle:"italic"}},"Sin subcategorias")
                  )
                );
              })
          )
        ),

        // ── USUARIOS ──
        tab==="Usuarios"&&isA&&e("div",null,
          e("div",{style:{display:"flex",justifyContent:"flex-end",marginBottom:11}},e("button",{onClick:()=>setModal({type:"addUser"}),style:btn(C.pr,"#fff","6px 11px")},"+ Nuevo usuario")),
          e("div",{style:{background:C.w,borderRadius:12,border:`1px solid ${C.border}`,overflow:"hidden"}},
            e("div",{style:{overflowX:"auto"}},
              e("table",{style:{width:"100%",borderCollapse:"collapse",minWidth:420}},
                e("thead",null,e("tr",null,["Usuario","Nombre","Rol",""].map(h=>e("th",{key:h,style:th},h)))),
                e("tbody",null,usuarios.map((u,i)=>e("tr",{key:u.id,style:{background:i%2===0?C.w:"#FAFBFE"}},
                  e("td",{style:td({fontWeight:600,fontSize:12})},u.user),
                  e("td",{style:td()},u.nombre),
                  e("td",{style:td()},e(Badge,{type:u.rol==="admin"?"purple":"blue"},u.rol==="admin"?"Admin":"Vendedor")),
                  e("td",{style:td()},e("div",{style:{display:"flex",gap:4}},
                    e("button",{onClick:()=>setModal({type:"editUser",data:u}),style:{...btn("#F3F4F6",C.text,"3px 7px"),borderRadius:7,fontSize:11}},"Editar"),
                    e("button",{onClick:async()=>{if(u.id===auth.id){alert("No puedes eliminar tu propia sesion.");return;}if(confirm("¿Eliminar usuario "+u.user+"?"))await delUsuario(u.id);},style:{...btn(C.dbg,C.red,"3px 7px"),borderRadius:7,fontSize:11}},"Eliminar")
                  ))
                ))
              )
            )
          )
        )
      )
    );

  return e.apply(React,["div",{style:{display:"flex",minHeight:"100vh",background:C.bg}},layerOverlay,layerSidebar,layerMain].concat(modalLayer));
}

const root=ReactDOM.createRoot(document.getElementById("root"));
root.render(e(App));
</script>
</body>
</html>
