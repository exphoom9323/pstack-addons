# pstack-addons

ส่วนเสริมของ [pstack](https://github.com/cursor/plugins/tree/main/pstack) สำหรับ Claude Code

playbook ของ pstack ทุกตัวจบด้วยการเปิด GitHub PR ส่วน plugin นี้มีอีก 2 ทางให้เลือก คือ merge ในเครื่องโดยไม่เปิด PR และเปิด MR บน GitLab

| skill | ใช้เมื่อ | ทำอะไร |
|---|---|---|
| `local-ship` | repo นี้ไม่เปิด PR หรือ MR | จัด commit เป็นหน่วยที่ตรวจได้ เขียน commit message แทนเนื้อหา PR แล้วรัน check ในเครื่อง หยุดรอคำสั่ง จากนั้น merge แบบ fast-forward เข้า main และ push เมื่อได้รับคำสั่ง |
| `gitlab-forge` | forge ของ repo เป็น GitLab | แปลงคำสั่ง `gh` ของ pstack เป็น `glab` สำหรับเปิด MR, ดูแล MR (pipeline, thread) และ merge MR |

ทั้งสองตัวไม่ได้ปิด model invocation ไว้ Claude จึงเรียกใช้เองได้เมื่อ playbook มาถึงขั้นนั้น หรือจะพิมพ์ `/pstack-addons:local-ship` หรือ `/pstack-addons:gitlab-forge` เองก็ได้

## ติดตั้ง

ต้องติดตั้ง pstack ก่อน

```bash
claude plugin marketplace add cursor/plugins
claude plugin install pstack@cursor-plugins
```

จากนั้นติดตั้ง plugin นี้จากโฟลเดอร์ในเครื่อง

```bash
claude plugin marketplace add ~/github/pstack-addons
claude plugin install pstack-addons@pstack-addons
```

ออกเวอร์ชันใหม่ (คนดูแล repo): แก้ skill แล้วเพิ่ม `version` ใน `plugins/pstack-addons/.claude-plugin/plugin.json` ทุกครั้ง เช่น 1.0.1 → 1.0.2 แล้ว commit และ push ถ้าไม่เพิ่มเลขเวอร์ชัน คำสั่งอัปเดตด้านล่างจะตอบว่า "already at the latest version" และไม่ดึงของใหม่

ฝั่งเครื่องที่ติดตั้งไว้ อัปเดตด้วยคำสั่งนี้ แล้วเปิด session ใหม่

```bash
claude plugin marketplace update pstack-addons
claude plugin update pstack-addons@pstack-addons
```

## ใส่ใน CLAUDE.md ของโปรเจกต์

ถ้าไม่ใส่ไว้ poteto-mode อาจทำตาม playbook ตรงๆ โดยไม่หา skill

**repo ที่ไม่เปิด PR:**

```
- เมื่อ playbook ของ pstack ถึงขั้น Opening a PR / Babysit / Shipping ให้ใช้ skill local-ship แทน
- ด่านตรวจ = make check
```

**repo ที่ใช้ GitLab** (ถ้า CLAUDE.md global ห้าม GitLab ต้องเขียนประโยคยกเว้นให้ชัด):

```
- forge = GitLab ใช้ skill gitlab-forge แทน gh ทุกครั้ง
- repo นี้ใช้ GitLab ได้ (ยกเว้นจากกฎ global)
- MR เข้า dev · squash: ไม่ · ลบ source branch หลัง merge: ใช่
```

## ทดสอบแล้ว

- `local-ship`: ทดสอบกับ repo ทดลองที่มี origin เป็น bare repo ในเครื่อง 4 กรณี
  - กรณีผู้ใช้ไม่อยู่: หยุดที่ด่าน merge
  - กรณีผู้ใช้สั่ง merge และ push: rebase แล้ว fast-forward แล้ว check ซ้ำ แล้ว push
  - (v1.0.1) กรณีทำงานบน main ตรงๆ: ใช้ origin/main เป็นฐาน จัด commit แล้ว push ไม่สร้าง branch ไม่ใช้ `branch -f`
  - (v1.0.1) กรณี hook บล็อก push: หยุด ไม่ใช้ `--no-verify` รายงาน `merged locally, push blocked` แล้วส่งคำสั่ง push ให้ผู้ใช้รันเอง
- `gitlab-forge`: ทดสอบแบบจำลองคำสั่ง 3 กรณี ยังไม่ได้รันกับ GitLab จริง flag ทั้งหมดเทียบกับเอกสาร glab (Dec 2026)
  - (v1.0.2) ตรวจ `glab --version` ก่อน และมีทางสำรองสำหรับ glab รุ่นเก่า (1.36 ไม่มี `--description-file` และ `--reply`) ถ้าไม่มี `--auto-merge` จะหยุด ไม่ merge

## License

MIT ดูไฟล์ [LICENSE](LICENSE)
