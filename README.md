# dominegit clone https://github.com/TUO-USERNAME/domain-appraisal.git
cd domain-appraisal
domain-appraisal/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│
├── frontend/
│   ├── package.json
│   ├── pages/
│   │   ├── index.js
│   ├── styles/
│   │   ├── globals.css

from fastapi import FastAPI
import uvicorn
import tldextract

app = FastAPI()

@app.get("/appraise")
def appraise(domain: str):
    # Estrai parti del dominio
    parts = tldextract.extract(domain)
    name = parts.domain
    suffix = parts.suffix

    # Logica base (mock)
    base_value = 100
    if len(name) <= 5:
        base_value += 200
    if suffix == "com":
        base_value += 300
    elif suffix in ["net", "org"]:
        base_value += 150

    result = {
        "domain": domain,
        "value_estimate": base_value,
        "metrics": {
            "length": len(name),
            "tld": suffix
        }
    }
    return result
fastapi
uvicorn
tldextract
{
  "name": "frontend",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "13.4.12",
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "tailwindcss": "^3.3.2"
  }
}
import { useState } from "react";

export default function Home() {
  const [domain, setDomain] = useState("");
  const [result, setResult] = useState(null);

  const handleSearch = async () => {
    const res = await fetch(`https://TUO-BACKEND-URL.onrender.com/appraise?domain=${domain}`);
    const data = await res.json();
    setResult(data);
  };

  return (
    <div className="flex flex-col items-center justify-center min-h-screen bg-gray-100">
      <h1 className="text-3xl font-bold mb-6">Domain Appraisal Tool</h1>
      <input
        type="text"
        value={domain}
        onChange={(e) => setDomain(e.target.value)}
        placeholder="Inserisci dominio (es: example.com)"
        className="border px-4 py-2 rounded w-80"
      />
      <button
        onClick={handleSearch}
        className="mt-4 px-6 py-2 bg-blue-600 text-white rounded"
      >
        Valuta
      </button>

      {result && (
        <div className="mt-6 p-4 bg-white shadow rounded w-80">
          <p><b>Dominio:</b> {result.domain}</p>
          <p><b>Stima valore:</b> ${result.value_estimate}</p>
          <p><b>Lunghezza:</b> {result.metrics.length}</p>
          <p><b>TLD:</b> {result.metrics.tld}</p>
        </div>
      )}
    </div>
  );
}
@tailwind base;
@tailwind components;
@tailwind utilities;
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TUO-USERNAME/domain-appraisal.git
git push -u origin main

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
