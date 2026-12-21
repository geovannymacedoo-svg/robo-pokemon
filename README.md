import os, re, json, base64, statistics, requests
from flask import Flask, request
from bs4 import BeautifulSoup

app = Flask(__name__)
TOKEN=os.getenv("WHATS_TOKEN"); PHONE_ID=os.getenv("PHONE_NUMBER_ID")
OPENAI_KEY=os.getenv("OPENAI_KEY"); MEU_NUMERO=os.getenv("MEU_NUMERO")
API=f"https://graph.facebook.com/v21.0/{PHONE_ID}"

def enviar(n,t):
    requests.post(f"{API}/messages",headers={"Authorization":f"Bearer {TOKEN}"},
        json={"messaging_product":"whatsapp","to":n,"type":"text","text":{"body":t}})

def baixar(media_id):
    url=requests.get(f"https://graph.facebook.com/v21.0/{media_id}",
        headers={"Authorization":f"Bearer {TOKEN}"}).json()["url"]
    img=requests.get(url,headers={"Authorization":f"Bearer {TOKEN}"}).content
    return base64.b64encode(img).decode()

def identificar(foto):
    r=requests.post("https://api.openai.com/v1/chat/completions",
        headers={"Authorization":f"Bearer {OPENAI_KEY}"},
        json={"model":"gpt-4o-mini","messages":[{"role":"user","content":[
        {"type":"text","text":'Identifique a carta Pokemon. Responda SO JSON: {"nome":"","numero":"","colecao":"","idioma":"","hp":""}'},
        {"type":"image_url","image_url":{"url":f"data:image/jpeg;base64,{foto}"}}]}]})
    return json.loads(r.json()["choices"][0]["message"]["content"])

def preco(c):
    termo=f"{c['nome']} {c['numero']}"
    link=f"https://www.ligapokemon.com.br/?view=cards/search&card={termo.replace(' ','+')}"
    try:
        html=requests.get(link,headers={"User-Agent":"Mozilla/5.0"},timeout=15).text
        texto=BeautifulSoup(html,"html.parser").get_text()
        vals=[float(v.replace(".","").replace(",","."))
              for v in re.findall(r"R\$\s*([\d.]+,\d{2})",texto)]
        vals=[v for v in vals if v>1]
        return link,(min(vals) if vals else None),(statistics.median(vals) if vals else None)
    except Exception:
        return link,None,None

def resposta(c):
    link,menor,medio=preco(c)
    base=f"🃏 {c['nome']} {c['numero']}\n{c['colecao']} | {c['idioma']}\n"
    if menor is None:
        return base+f"Não li o preço automático.\nConfere: {link}"
    inicial=round(menor*0.6)
    incremento=50 if menor>500 else 5
    return (base+f"\n💰 Liga Pokemon\nMenor: R$ {menor:.2f}\nMedio: R$ {medio:.2f}\n{link}\n\n"
            f"🔨 LEILAO\n{c['nome']} {c['numero']}\nLance inicial: R$ {inicial}\n"
            f"Incrementos: R$ {incremento}\nEncerra 24h apos o ultimo lance\nFrete por conta do comprador")

@app.get("/webhook")
def verificar():
    return request.args.get("hub.challenge","") if request.args.get("hub.verify_token")=="meurobo123" else ("erro",403)

@app.post("/webhook")
def receber():
    try:
        msg=request.json["entry"][0]["changes"][0]["value"]["messages"][0]
        if msg["from"]!=MEU_NUMERO: return "ok"
        if msg["type"]=="image":
            enviar(msg["from"],"Recebi! Identificando... 🔍")
            enviar(msg["from"],resposta(identificar(baixar(msg["image"]["id"]))))
        else:
            enviar(msg["from"],"Manda a foto da frente da carta 📸")
    except Exception as e: print(e)
    return "ok"

if __name__=="__main__":
    app.run(host="0.0.0.0",port=int(os.getenv("PORT",5000)))
