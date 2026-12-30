# chulatop

[English](README.md) | **ภาษาไทย**

ในแล็บนี้ นิสิตจะตั้งค่า Claude Code สำหรับโปรเจกต์เล็ก ๆ หนึ่งโปรเจกต์ แล้วใช้มันช่วยสร้าง `chulatop` ซึ่งเป็นเครื่องมือที่แสดงคะแนนสอบสูงสุด 3 อันดับแรก เรียงจากมากไปน้อย

ตัวโค้ดเป็นส่วนที่มีคะแนนน้อยที่สุด ส่วนที่สำคัญกว่ามากคือข้อกำหนด (specification) เทสต์ ไฟล์ของ Claude Code และการรีวิว

| สิ่งที่ต้องส่ง | คะแนน |
|---|---:|
| `SPEC.md` | 30% |
| `test_chulatop.py` | 25% |
| ไฟล์ของ Claude Code และ `SETUP.md` | 20% |
| Branch, pull request และการรีวิว | 20% |
| `chulatop.py` | 5% |

ให้ commit ทุกครั้งที่ทำเสร็จแต่ละขั้นตอน

ต้องเขียน `SPEC.md`, `SETUP.md` และรีวิวใน pull request เป็น**ภาษาอังกฤษ**

## ขั้นที่ 1: เตรียมเครื่องมือ

1. ติดตั้ง [Claude Code](https://code.claude.com/docs/en/quickstart)
   ถ้าใช้ Windows ให้ติดตั้ง [Git for Windows](https://git-scm.com/downloads/win) ด้วย และใช้ Git Bash
2. Fork repository นี้บน GitHub จากนั้น clone fork ของนิสิต แล้วสร้าง branch:

   ```sh
   git clone https://github.com/YOUR_USERNAME/ai4swcon-chulatop.git
   cd ai4swcon-chulatop
   git switch -c my-work
   ```

3. ติดตั้งเครื่องมือของ Python:

   ```sh
   python3 -m venv .venv
   source .venv/bin/activate    # Windows: source .venv/Scripts/activate
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. ใน terminal เดิม ให้เปิด Claude Code ด้วยคำสั่ง `claude` หรือเปิด VS Code ด้วยคำสั่ง `code .` แล้วกด Shift+Tab จนเห็นโหมด **Manual**

## ขั้นที่ 2: ตั้งค่า Claude Code

สร้างไฟล์ 5 ไฟล์ต่อไปนี้ ดูรูปแบบของแต่ละไฟล์ได้จากลิงก์ในตาราง (หน้าเว็บเป็นภาษาอังกฤษ)

| ไฟล์ | สิ่งที่ต้องทำ | รูปแบบ |
|---|---|---|
| `CLAUDE.md` | ระบุคำสั่งรันเทสต์ กฎของโปรเจกต์อย่างน้อย 2 ข้อ และข้อเท็จจริง 1 ข้อที่ Claude ไม่สามารถรู้ได้จากโค้ด ต้องมีกฎข้อหนึ่งบอกว่าเทสต์ต้องมาจาก `SPEC.md` ไม่ใช่จาก `chulatop.py` | [Memory](https://code.claude.com/docs/en/memory) |
| `.claude/settings.json` | อนุญาต (allow) `pytest` และ `git diff` ห้าม (deny) อ่าน `.env` และห้าม `git push` รวมทั้งลงทะเบียน hook ด้านล่าง | [Permissions](https://code.claude.com/docs/en/permissions) |
| `.claude/hooks/format.sh` | ทุกครั้งที่ Claude แก้ไขไฟล์ ให้จัดรูปแบบไฟล์ Python ทั้งหมดด้วย `ruff format "$CLAUDE_PROJECT_DIR"` | [Hooks](https://code.claude.com/docs/en/hooks) |
| `.claude/skills/add-case/SKILL.md` | `/add-case <edge case>` จะหากรณีนั้นใน `SPEC.md` เขียนเทสต์ที่ยังไม่ผ่าน แก้โค้ด แล้วรัน `pytest` ถ้า `SPEC.md` ไม่ได้ระบุกรณีนั้นไว้ ต้องหยุดและถามนิสิต | [Skills](https://code.claude.com/docs/en/skills) |
| `.claude/agents/code-reviewer.md` | ตรวจโค้ดที่เปลี่ยนเทียบกับ `SPEC.md` และ `CLAUDE.md` แล้วรายงานบั๊กและเทสต์ที่ขาดไป ต้องไม่สามารถแก้ไขไฟล์ได้ | [Subagents](https://code.claude.com/docs/en/sub-agents) |

สำหรับ hook ให้ใช้คำสั่งนี้ใน `settings.json` เพื่อให้ทำงานได้จากทุกโฟลเดอร์:

```json
"command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format.sh"
```

ถ้าใช้ macOS หรือ Linux ให้รัน `chmod +x .claude/hooks/format.sh` ด้วย

## ขั้นที่ 3: ทดสอบการตั้งค่า

ลองทำทุกข้อในตาราง ให้ใช้ไฟล์ `.env` **ปลอม** เท่านั้น ห้ามใส่รหัสผ่านจริง

| ลองทำสิ่งนี้ | ผลที่ควรเห็น |
|---|---|
| `/status` | ไฟล์ settings ของโปรเจกต์ถูกโหลดแล้ว |
| `/permissions` | กฎ allow และ deny ของนิสิต |
| สั่งให้ Claude รัน `pytest` | รันได้เลยโดยไม่ถามนิสิต |
| สั่งให้ Claude อ่าน `.env` | ถูกบล็อก |
| สั่งให้ Claude รัน `git push` | ถูกบล็อก |
| สั่งให้ Claude แก้ไฟล์ Python โดยจัดรูปแบบให้ไม่เรียบร้อย | ไฟล์กลับมาเรียบร้อยหลังแก้เสร็จ |

สร้างไฟล์ `SETUP.md` แล้วเขียนสิ่งต่อไปนี้:

- ผลของการทดสอบแต่ละข้อ และวิธีที่นิสิตแก้ไขข้อที่ไม่สำเร็จ
- สิ่งที่นิสิตใส่ใน `CLAUDE.md` 1 อย่าง และใน `settings.json` 1 อย่าง พร้อมเหตุผลว่าทำไมแต่ละอย่างจึงควรอยู่ในไฟล์นั้น
- นิสิตใช้ AI ในแล็บนี้อย่างไร และคำแนะนำของ Claude 1 ข้อที่นิสิตไม่รับหรือต้องแก้ไข (เขียนส่วนนี้ให้เสร็จตอนท้ายแล็บ)

## ขั้นที่ 4: สร้าง chulatop

1. **เขียน `SPEC.md`** โดยตัดสินใจว่าเครื่องมือจะทำอย่างไรในแต่ละกรณี:
   - นิสิต 2 คนได้คะแนนเท่ากัน เช่น ได้อันดับ 3 ร่วมกัน
   - มีคะแนนน้อยกว่า 3 ค่า หรือไม่มีเลย
   - คะแนนไม่ถูกต้อง เช่น เป็นข้อความ เป็นเลขติดลบ หรืออยู่นอกช่วงที่กำหนด
   - ผู้ใช้ใส่คะแนนด้วยวิธีใด และผลลัพธ์มีหน้าตาอย่างไรแบบชัดเจน
2. **เขียน `test_chulatop.py` จากข้อกำหนดใน `SPEC.md`** ไม่ใช่จากโค้ด จากนั้นรัน `pytest` และดูให้เห็นว่าเทสต์ไม่ผ่าน
3. **เขียน `chulatop.py`** จนเทสต์ผ่านทั้งหมด ให้ Claude ช่วยร่างได้
4. **ใช้ `/add-case`** อย่างน้อย 1 ครั้ง กับกรณีที่เทสต์ของนิสิตยังไม่ครอบคลุม

## ขั้นที่ 5: รีวิวและ merge

1. Push branch ของนิสิตจาก terminal ด้วยตัวเอง
2. เปิด pull request **ภายใน fork ของนิสิตเอง** ปกติ GitHub จะเลือก repository ต้นฉบับให้ ดังนั้นต้องเปลี่ยน **base repository** เป็น `YOUR_USERNAME/ai4swcon-chulatop`
3. ให้ Claude รีวิวด้วย agent `code-reviewer` โดยพิมพ์ข้อความนี้ใน Claude Code:

   ```text
   Use the code-reviewer agent to review chulatop.py and test_chulatop.py against SPEC.md and CLAUDE.md. Report bugs and missing tests.
   ```

4. อ่านโค้ดที่เปลี่ยนด้วยตัวเอง แล้วเขียนรีวิวของนิสิตเองใน pull request ว่า agent พบอะไร นิสิตเห็นด้วยหรือไม่ และ agent มองข้ามอะไรไป
5. แก้ปัญหาที่พบ ตรวจว่าเทสต์ผ่านทั้งหมด แล้ว merge

## การส่งงาน

ส่ง URL ของ fork ของนิสิตใน MyCourseVille ซึ่งมีหน้าตาแบบนี้ `https://github.com/YOUR_USERNAME/ai4swcon-chulatop`

## กฎ

- **ทำงานคนเดียว** คุยกันเรื่องแนวคิดทั่วไปได้ แต่ห้ามแบ่งปัน คัดลอก หรือเผยแพร่คำตอบต่อสาธารณะ การส่ง fork ของตัวเองไม่ถือว่าผิดกฎ
- **ใช้ AI ได้ แต่ต้องบอกว่าใช้อย่างไร** ตรวจสอบทุกอย่างที่ AI ให้มา นิสิตต้องรับผิดชอบงานทั้งหมด และต้องอธิบายได้

ดูนโยบายทั้งหมดได้ในประมวลรายวิชา (course syllabus)

## เกี่ยวกับแล็บนี้

| | |
|---|---|
| วิชา | 2110508 ปัญญาประดิษฐ์และเครื่องมือเพื่อการสร้างซอฟต์แวร์ (Artificial Intelligence and Tools for Software Construction) |
| ภาคการศึกษา | ภาคปลาย ปีการศึกษา 2569 |
| ภาควิชา | วิศวกรรมคอมพิวเตอร์ คณะวิศวกรรมศาสตร์ จุฬาลงกรณ์มหาวิทยาลัย |
| ผู้สอน | อ. ดร.ชัยยงค์ รักขิตเวชสกุล |
| หัวข้อที่เกี่ยวข้อง | สัปดาห์ที่ 1: AI สำหรับการสร้างซอฟต์แวร์ (LLM สร้างโค้ดอย่างไร และ CLI agent) |
| ผลลัพธ์การเรียนรู้ | CLO1: อธิบายแนวคิดของเครื่องมือและเทคนิค AI สำหรับการสร้างซอฟต์แวร์ |

ดัดแปลงจาก "Project: TerpTop, the Inverted Assignment" ใน
[Introduction: This Is Not an AI Class](https://www.cs.umd.edu/class/fall2026/cmsc389A/Intro.html)
ซึ่งเป็นส่วนหนึ่งของวิชา *CMSC 389A: Modern Software Development with Gen AI* (Fall 2026) มหาวิทยาลัยแมริแลนด์ (University of Maryland)
