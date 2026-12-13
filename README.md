# Web-Recon
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/296d90ba-61f5-4a56-a16f-e7e3d6f65531" />


#  Разведка сайта: 3 базовые команды

>  Только для своих сайтов и легальных полигонов. Разведка чужих сайтов без разрешения незаконна.

---

## Что менять в командах

- `ВАШ-САЙТ.com` → твой домен (например, `nyafudesu.asia`)
- `FUZZ` → **не трогай**, это метка для `ffuf`
- Пути `/usr/share/...` → оставь как есть (готовые словари в Kali)

Проверка, что сайт жив:
```bash
curl -sI https://ВАШ-САЙТ.com/ | head -3
```

---

## 1. Что за сайт — whatweb

Снимает «отпечаток»: сервер, CDN, фреймворк, заголовки безопасности.

```bash
whatweb -v https://ВАШ-САЙТ.com/
```

**Что смотреть:**

| В выводе | Значение |
|---|---|
| `Server: cloudflare` | сайт за Cloudflare, реальный IP скрыт |
| `x-nextjs-*` | фреймворк Next.js |
| `Strict-Transport-Security` | HSTS включён |
| `X-Frame-Options: DENY` | защита от clickjacking |

Если команды нет: `sudo apt install whatweb -y`

---

## 2. Что скрыто — ffuf

Ищет пути и файлы, которых не видно в меню (`/admin`, `/backup`, `/api`).

```bash
ffuf -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt \
     -u https://ВАШ-САЙТ.com/FUZZ -ac -rate 10 -t 5
```

**Флаги:**

| Флаг | Что делает |
|---|---|
| `-w` | файл словаря |
| `-u` | адрес сайта, `FUZZ` — метка замены |
| `-ac` | отсеивает «мусор» (стандартную 404) |
| `-rate 10` | 10 запросов/сек (вежливо) |
| `-t 5` | 5 потоков |

Нет словаря: `sudo apt update && sudo apt install seclists -y`

Мини-словарь для теста:
```bash
printf "admin\nlogin\napi\nbackup\nrobots.txt\n" > ~/my_wordlist.txt
ffuf -w ~/my_wordlist.txt -u https://ВАШ-САЙТ.com/FUZZ -ac
```

**Пример результата:**
```
robots.txt   [Status: 301, Size: 162, Words: 5, Lines: 8, Duration: 38ms]
```

`Status` — код ответа. `301/302/308` — редирект. Если **не 404** — путь существует, переходи к шагу 3.

---

## 3. Что внутри найденного — curl

`ffuf` говорит «тут что-то есть», `curl` показывает **что именно**.

```bash
# заголовки
curl -sI https://ВАШ-САЙТ.com/robots.txt

# тело
curl -s https://ВАШ-САЙТ.com/robots.txt

# если был редирект (301/302/308) — идти по нему
curl -sIL https://ВАШ-САЙТ.com/robots.txt
```

**Флаги:** `-I` — только заголовки, `-s` — тихий режим, `-L` — идти по редиректам.

Пример: `ffuf` нашёл `robots.txt [Status: 301]` → `curl -sIL ...` покажет цепочку `301 → 200` и содержимое.

---

## Порядок

```
whatweb → ffuf → curl
(понять сайт → найти скрытое → изучить найденное)
```

---

## Частые ошибки

| Ошибка | Причина | Решение |
|---|---|---|
| `stat .../wordlist.txt: no such file` | словаря нет по пути | `ls -la ~/my_wordlist.txt` или укажи полный путь |
| `bash: s: команда не найдена` | опечатка | `ls -la` (две буквы: `l` и `s`) |
| `https://site//FUZZ` | двойной слэш | `https://site/FUZZ` |
| `-ac` не помогает, вывод пустой | словарь не загрузился | сначала проверь `-w` |

---

##  Дисклеймер

Материал предоставлен **исключительно в образовательных целях**. Все команды — только для сайтов, которыми вы владеете, или для легальных полигонов (ffuf.me, PortSwigger Academy, DVWA, Juice Shop). Автор не несёт ответственности за неправомерное использование.
