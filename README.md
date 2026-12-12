# NorthGames Database

Database game Steam dalam format JSON, plus kumpulan file `.lua` per AppID.
Dipakai sebagai sumber data untuk aplikasi library game NorthGames.

## Isi Repo

```
database/
├── games/
│   ├── index.json        # daftar semua part + total game
│   ├── part-001.json     # 1000 game per file
│   ├── part-002.json
│   └── ...               # sampai part-205.json
└── lua_ID/
    ├── 1031920.lua       # nama file = AppID Steam
    └── ...
```

| Folder | Keterangan |
| --- | --- |
| `games/` | Data seluruh game Steam (±204.563 game), dipecah jadi 205 file JSON |
| `lua_ID/` | File `.lua` per AppID Steam |

## Kenapa Dipecah?

Data lengkapnya berukuran ±3,2 GB, sedangkan GitHub membatasi 100 MB per file.
Jadi data dipecah menjadi beberapa file JSON kecil (±16 MB per file). Isinya sama
dengan data aslinya, hanya dipotong per 1000 game.

## Format

Setiap `part-XXX.json` adalah array JSON berisi objek game:

```json
[
  { "...": "data game 1" },
  { "...": "data game 2" }
]
```

`index.json` berisi total game dan daftar file:

```json
{
  "total": 204563,
  "files": [
    { "file": "part-001.json", "count": 1000 },
    { "file": "part-002.json", "count": 1000 }
  ]
}
```

## Cara Pakai

Base URL:

```
https://raw.githubusercontent.com/NorthGamesID/database/main/games/
```

Ambil `index.json` dulu, lalu ambil part yang dibutuhkan.

### Ambil satu part

```js
const base = 'https://raw.githubusercontent.com/NorthGamesID/database/main/games/';

const part = await (await fetch(base + 'part-001.json')).json();
console.log(part.length); // 1000
```

### Ambil semua game

```js
const base = 'https://raw.githubusercontent.com/NorthGamesID/database/main/games/';

async function getAllGames() {
  const index = await (await fetch(base + 'index.json')).json();
  const all = [];
  for (const f of index.files) {
    const part = await (await fetch(base + f.file)).json();
    all.push(...part);
  }
  return all; // 204.563 game
}
```

Total download semua part ±3,2 GB, jadi sebaiknya hasilnya disimpan (cache) di
sisi aplikasi dan tidak diunduh ulang setiap kali dibuka.

### Ambil file Lua berdasarkan AppID

```
https://raw.githubusercontent.com/NorthGamesID/database/main/lua_ID/{AppID}.lua
```

Contoh: `https://raw.githubusercontent.com/NorthGamesID/database/main/lua_ID/1031920.lua`

## Catatan

- Data diambil dari Steam. Repo ini tidak berafiliasi dengan Valve atau Steam.
- Data bisa berubah saat ada update. Cek `total` di `index.json` untuk jumlah terbaru.
- Jangan mengunduh seluruh part berulang kali dalam waktu singkat karena
  raw.githubusercontent.com punya rate limit.

## Kontribusi

Temukan data yang salah atau kurang? Buka [Issue](https://github.com/NorthGamesID/database/issues)
atau kirim Pull Request.
