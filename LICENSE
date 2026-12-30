// WµR.js · Slave · keine eigenen Werte, keine Entscheidung, kein Speicher
const NETZ=["LAN","WAN","WLAN","VPN","LOCAL","UNKNOWN"];
export const WµR={
 name:"WµR",type:"eintritt",mark:true,
 run(pxOut={}){
  const netz=NETZ.includes(pxOut.netz)?pxOut.netz:"UNKNOWN";
  const pipe=pxOut.pipe===6?6:pxOut.pipe===3?3:"UNKNOWN";
  return{
   move:"WµR",action:"eintritt",mark:true,
   role:pxOut.role??"UNKNOWN",
   text:pxOut.text??"",
   call:pxOut.call??"UNKNOWN",
   netz,pipe,
   state:pipe==="UNKNOWN"?"UNKNOWN":"WEITER",
   eigeneWerte:false,entscheidung:false,gespeichert:false,
   info:"WµR → Eintritt markiert → "+netz+" → Pipe "+pipe
  };
 }
};
export default WµR;
