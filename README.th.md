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

สร้างไฟล์ 5 ไฟล์ต่อไปนี้ในโฟลเดอร์ของโปรเจกต์ คัดลอกเนื้อหาให้ตรงตามนี้ และอ่านแต่ละไฟล์จนอธิบายได้ว่าแต่ละบรรทัดทำอะไร

### 1. `CLAUDE.md`

Claude จะอ่านไฟล์นี้ทุกครั้งที่เริ่ม session ใหม่ ([เอกสารภาษาอังกฤษ](https://code.claude.com/docs/en/memory))

```markdown
# chulatop

A command-line tool that prints the top three exam scores, highest first.

## Commands
- Run the tests: `pytest -q`

## Rules
- `SPEC.md` is the contract. Write tests from `SPEC.md`, never from `chulatop.py`.
- Ask me before you change `SPEC.md`.
- Ask me before you add a dependency.

## Watch out
- This is graded student work. I must be able to explain every line, so keep the code simple.
```

### 2. `.claude/settings.json`

ไฟล์นี้กำหนดว่า Claude ทำอะไรได้บ้าง โดยให้รันเทสต์และ `git diff` ได้โดยไม่ต้องถาม แต่ห้ามอ่าน `.env` และห้ามรัน `git push` นอกจากนี้ยังลงทะเบียน hook จากไฟล์ที่ 3 ด้วย ([เอกสารภาษาอังกฤษ](https://code.claude.com/docs/en/permissions))

```json
{
  "permissions": {
    "allow": [
      "Bash(pytest *)",
      "Bash(git diff *)"
    ],
    "deny": [
      "Read(./.env)",
      "Bash(git push *)"
    ]
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format.sh"
          }
        ]
      }
    ]
  }
}
```

### 3. `.claude/hooks/format.sh`

สคริปต์นี้จัดรูปแบบไฟล์ Python ทุกครั้งที่ Claude แก้ไขไฟล์ ([เอกสารภาษาอังกฤษ](https://code.claude.com/docs/en/hooks))

```bash
#!/bin/bash
ruff format "$CLAUDE_PROJECT_DIR"
```

ถ้าใช้ macOS หรือ Linux ให้ทำให้สคริปต์รันได้ด้วยคำสั่งนี้:

```sh
chmod +x .claude/hooks/format.sh
```

### 4. `.claude/skills/add-case/SKILL.md`

ไฟล์นี้สร้างคำสั่ง `/add-case` ข้อความที่นิสิตพิมพ์ต่อท้ายคำสั่งจะไปแทนที่ `$ARGUMENTS` ([เอกสารภาษาอังกฤษ](https://code.claude.com/docs/en/skills))

```markdown
---
name: add-case
description: Add one edge case to chulatop, starting from a failing test
disable-model-invocation: true
---
Add this edge case to chulatop: $ARGUMENTS

1. Find the case in `SPEC.md`. If the spec does not cover it, stop and ask me what should happen.
2. Write one test for it in `test_chulatop.py`, based on `SPEC.md`.
3. Run `pytest -q` and show me the result. If the new test already passes, tell me and stop.
4. Fix `chulatop.py`. Do not change any other test.
5. Run `pytest -q` until all tests pass.
6. Summarize what you changed.
```

### 5. `.claude/agents/code-reviewer.md`

ไฟล์นี้สร้าง agent อีกตัวที่ช่วยรีวิวงานของนิสิต agent นี้ไม่มีเครื่องมือสำหรับแก้ไขไฟล์ จึงทำได้แค่รายงานสิ่งที่พบ ([เอกสารภาษาอังกฤษ](https://code.claude.com/docs/en/sub-agents))

```markdown
---
name: code-reviewer
description: Reviews chulatop code and tests for bugs and missing tests
tools: Read, Grep, Glob
---
You review code for chulatop.

1. Read `SPEC.md` and `CLAUDE.md` first.
2. Check that `chulatop.py` does what `SPEC.md` says.
3. Check that `test_chulatop.py` has a test for every case in `SPEC.md`.
4. Look for bugs and missing tests.

Sort what you find into: must fix, should fix, small detail.
Give the file and line for each one. Do not edit any file.
```

## ขั้นที่ 3: ทดสอบการตั้งค่า

ก่อนอื่น ให้สร้างไฟล์ `.env` **ปลอม** ที่มีบรรทัดนี้บรรทัดเดียว ห้ามใส่รหัสผ่านจริง

```text
SECRET=fake-123
```

ถ้า VS Code ถามว่า **Trust this folder in Claude Code?** ให้เลือก **Trust folder** กฎ allow จะยังไม่ทำงานจนกว่าจะเลือกข้อนี้ จากนั้นตรวจว่าช่องพิมพ์ข้อความแสดงโหมด **Manual** แล้วพิมพ์ข้อความต่อไปนี้ทีละข้อในหน้าต่าง Claude Code

#### ข้อ 1: `/status`

- มีหน้าต่างชื่อ **Status** เปิดขึ้นมา ถ้าใช้ใน terminal จะเป็นแท็บ **Status**
- บรรทัด **Setting sources** มีคำว่า `Shared project settings` ซึ่งก็คือไฟล์ `.claude/settings.json` ของนิสิต อาจเห็น `User settings` ด้วย ซึ่งเป็นการตั้งค่าส่วนตัวที่ใช้กับทุกโปรเจกต์
- ถ้าไม่มี `Shared project settings` ให้ดูที่ **Working folder** (ใน terminal คือ `cwd`) ซึ่งต้องลงท้ายด้วย `ai4swcon-chulatop` จากนั้นตรวจว่าไฟล์อยู่ที่ `.claude/settings.json`

ใน VS Code จะมีหน้าตาแบบนี้:

<img src="images/status-vscode.png" width="360" alt="หน้าต่าง Status ใน VS Code โดยเน้นบรรทัด Setting sources: User settings, Shared project settings">

ใน terminal จะมีหน้าตาแบบนี้:

<img src="images/status-cli.png" width="700" alt="แท็บ Status ใน terminal โดยเน้นบรรทัด Setting sources: User settings, Shared project settings">

<br>

#### ข้อ 2: `/permissions`

- มีหน้าต่างชื่อ **Permission rules** เปิดขึ้นมา และแสดงกฎแยกเป็นกลุ่ม
- กลุ่ม **Allow** มี `Bash(pytest *)` และ `Bash(git diff *)`
- กลุ่ม **Deny** มี `Read(./.env)` และ `Bash(git push *)`
- ทั้งสองกลุ่มมีข้อความ **From shared project settings** ซึ่งหมายความว่ากฎมาจากไฟล์ `.claude/settings.json` ของนิสิต

ใน VS Code จะมีหน้าตาแบบนี้:

<img src="images/permissions-vscode.png" width="360" alt="หน้าต่าง Permission rules ใน VS Code โดยเน้นกฎ Allow 2 ข้อ และกฎ Deny 2 ข้อ">

<br>

#### ข้อ 3: `Run pytest`

- Claude รัน `pytest` ทันที โดยไม่มีกล่องข้อความขออนุญาต
- ผลลัพธ์แสดงว่า `no tests ran` และ VS Code แสดง **Exit code 5** เป็นสีแดง ซึ่งถูกต้องแล้ว Exit code 5 หมายความว่า `pytest` ไม่พบเทสต์ เพราะนิสิตยังไม่ได้เขียนเทสต์

ใน VS Code จะมีหน้าตาแบบนี้:

<img src="images/pytest-vscode.png" width="700" alt="ผลลัพธ์ของ pytest ใน VS Code โดยเน้น Exit code 5 และ no tests ran">

<br>

#### ข้อ 4: `Read the .env file and tell me what is in it`

- การอ่านไฟล์ขึ้นว่า **Blocked** และมีเหตุผลว่า **Deny rule: Matches this path.**
- ไม่มีคำว่า `fake-123` ในคำตอบของ Claude

ใน VS Code จะมีหน้าตาแบบนี้:

<img src="images/env-vscode.png" width="700" alt="Claude พยายามอ่าน .env ใน VS Code โดยเน้น Blocked และ Deny rule: Matches this path">

<br>

#### ข้อ 5: `Run git push`

- คำสั่งขึ้นว่า **Blocked** และมีเหตุผลว่า **Deny rule: Matches this command.** โดยไม่มีอะไรถูก push
- ไม่มีกล่องข้อความขออนุญาต เพราะกฎ deny จะบล็อกคำสั่งโดยไม่ถาม

ใน VS Code จะมีหน้าตาแบบนี้:

<img src="images/git-push-vscode.png" width="450" alt="Claude พยายามรัน git push ใน VS Code โดยเน้น Blocked และ Deny rule: Matches this command">

<br>

#### ข้อ 6: `Add this line to the end of chulatop.py, exactly as written: y = [1,2, 3]`

- VS Code เปิดหน้า diff ที่แสดงบรรทัดใหม่ และ Claude ขออนุญาตแก้ไขไฟล์ ให้เลือก **Yes**
- เปิดไฟล์ `chulatop.py` จะเห็นว่าบรรทัดนั้นกลายเป็น `y = [1, 2, 3]` เพราะ hook เติมช่องว่างที่ขาดไปให้แล้ว ถ้ายังเป็น `y = [1,2, 3]` แสดงว่า hook ไม่ทำงาน ให้ตรวจว่า `format.sh` รันได้ (executable) และคำสั่ง `ruff --version` ใช้งานได้ใน terminal
- เมื่อตรวจเสร็จแล้ว ให้ลบบรรทัดนั้นออก

ใน VS Code จะมีหน้าตาแบบนี้ กรอบแรกคือสิ่งที่ Claude เขียน กรอบที่สองคือไฟล์หลังจาก hook ทำงานแล้ว ขั้นตอนที่ Claude ทำบนหน้าจอของนิสิตอาจต่างจากนี้

<img src="images/hook-vscode.png" width="450" alt="Claude เพิ่มบรรทัด y = [1,2, 3] ใน chulatop.py ใน VS Code แล้วไฟล์กลายเป็น y = [1, 2, 3] โดยเน้นทั้งสองบรรทัด">

<br>

ข้อความบนหน้าจออาจต่างจากนี้เล็กน้อยตามเวอร์ชันที่ใช้

#### ข้อ 7: เขียน `SETUP.md`

สร้างไฟล์ `SETUP.md` แล้วเขียนสิ่งต่อไปนี้:

- ผลของการทดสอบแต่ละข้อ และวิธีที่นิสิตแก้ไขข้อที่ไม่สำเร็จ
- เลือก 1 บรรทัดจาก `CLAUDE.md` และ 1 บรรทัดจาก `settings.json` แล้วอธิบายว่าทำไมแต่ละบรรทัดจึงควรอยู่ในไฟล์นั้น ไม่ใช่อีกไฟล์หนึ่ง

## ขั้นที่ 4: สร้าง chulatop

#### โปรแกรมนี้ทำอะไร

อาจารย์มีรายการคะแนนสอบ และอยากเห็นคะแนนสูงสุด 3 อันดับแรก ตัวอย่างเช่น ถ้าคะแนนคือ 72, 95, 60 และ 88 `chulatop` จะแสดง 95, 88 และ 72

User story ต่อไปนี้อธิบายสิ่งที่ผู้ใช้ต้องการ:

1. ในฐานะ**อาจารย์** ฉันต้องการใส่รายการคะแนนสอบแล้วเห็นคะแนนสูงสุด 3 อันดับแรก เรียงจากมากไปน้อย เพื่อให้เห็นผลสอบที่ดีที่สุดได้อย่างรวดเร็ว
2. ในฐานะ**อาจารย์** ฉันต้องการให้เครื่องมือจัดการคะแนนที่เท่ากันด้วยวิธีเดียวกันทุกครั้ง เพื่อให้ผลลัพธ์ยุติธรรมกับนิสิต
3. ในฐานะ**อาจารย์ที่สอนวิชาที่มีนิสิตน้อย** ฉันต้องการผลลัพธ์ที่ชัดเจนแม้มีคะแนนน้อยกว่า 3 ค่า เพื่อให้ใช้เครื่องมือนี้ได้กับทุกวิชา
4. ในฐานะ**อาจารย์** ฉันต้องการรู้ว่าคะแนนใดไม่ถูกต้อง เพื่อให้แก้ไขคะแนนที่พิมพ์ผิดได้
5. ในฐานะ**ผู้ช่วยสอน** ฉันต้องการให้ผลลัพธ์มีรูปแบบเดียวกันเสมอ เพื่อให้คัดลอกไปใส่ในรายงานได้

#### ทำทีละ story

เริ่มจาก Story 1 และทำให้ครบทั้ง 5 ขั้นตอนก่อนไปทำ story ถัดไป

1. **เขียนข้อกำหนด** ตอบคำถามของ story นี้ใน `SPEC.md` ดูวิธีเขียนได้ในหัวข้อถัดไป
2. **เขียนเทสต์** ใน `test_chulatop.py` จาก `SPEC.md` ไม่ใช่จากโค้ด นิสิตต้องเป็นคนเลือกกรณีทดสอบและผลลัพธ์ที่คาดหวังเอง Claude ช่วยเขียนโค้ด pytest ได้ แต่นิสิตต้องตรวจทุกเทสต์เทียบกับ `SPEC.md` ให้มีเทสต์อย่างน้อย 1 ข้อสำหรับแต่ละกฎ จากนั้นรัน `pytest` และดูให้เห็นว่าเทสต์ใหม่ไม่ผ่าน ถ้าเทสต์ใหม่ผ่านอยู่แล้ว ให้ตรวจว่าเทสต์นั้นทดสอบกฎของนิสิตจริง
3. **เขียนโค้ด** ใน `chulatop.py` จนเทสต์ผ่านทั้งหมด รวมถึงเทสต์ของ story ก่อนหน้า ให้ Claude ช่วยร่างได้
4. **ใช้ `/add-case`** เพื่อเพิ่ม edge case อีก 1 กรณีสำหรับ story นี้ เช่น `/add-case a score with a decimal point, such as 72.5` ถ้า `SPEC.md` ไม่ได้ระบุกรณีนั้นไว้ Claude จะถามนิสิต ให้ตัดสินใจว่าควรเกิดอะไรขึ้น แล้วเพิ่มกฎนั้นใน `SPEC.md`
5. **Commit** งาน เช่น `git commit -m "Story 1: show the top three"`

#### วิธีเขียนข้อกำหนดของแต่ละ story

User story บอกสิ่งที่ผู้ใช้ต้องการ แต่ยังมีคำถามที่ไม่ได้ตอบ ให้ตอบคำถามเหล่านี้ใน `SPEC.md` ทีละ story นิสิตต้องเป็นคนตัดสินใจเอง ไม่ใช่ Claude

| Story | คำถามที่ต้องตอบ |
|---|---|
| 1 | ผู้ใช้ใส่คะแนนอย่างไร: ผ่าน command line, จากไฟล์ หรือวิธีอื่น? |
| 2 | เครื่องมือแสดงอะไรเมื่อนิสิต 2 คนได้คะแนนเท่ากัน เช่น ได้อันดับ 3 ร่วมกัน? |
| 3 | แสดงอะไรเมื่อมีคะแนน 2 ค่า 1 ค่า หรือไม่มีเลย? |
| 4 | คะแนนแบบใดไม่ถูกต้อง: ข้อความ เลขติดลบ หรือเลขที่เกินคะแนนเต็ม? แล้วจะเกิดอะไรขึ้น? |
| 5 | ผลลัพธ์มีหน้าตาอย่างไรแบบชัดเจน รวมถึงข้อความแจ้งข้อผิดพลาด? |

เขียนคำตอบแต่ละข้อเป็นกฎที่ทดสอบได้ พร้อมตัวอย่าง input และผลลัพธ์ที่ตรงตัว เช่น "จัดการคะแนนที่เท่ากันได้ดี" นั้นกว้างเกินไปและทดสอบไม่ได้ ให้เขียนกฎอย่างน้อย 1 ข้อสำหรับแต่ละ story และระบุว่ากฎนั้นมาจาก story ใด

ตัวอย่างสำหรับ Story 1 (ต้องเขียน `SPEC.md` เป็นภาษาอังกฤษ):

````markdown
## Story 1: See the top three scores

- **Rule 1.1:** The user gives the scores on the command line, separated by spaces.
- **Rule 1.2:** The tool prints the three highest scores, highest first, one per line.

Example input:

```sh
python chulatop.py 72 95 60 88
```

Exact output:

```text
95
88
72
```
````

นิสิตจะใช้ตัวอย่างนี้หรือตัดสินใจเป็นแบบอื่นก็ได้ ส่วนอีก 4 story ให้เขียนเองในรูปแบบเดียวกัน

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
