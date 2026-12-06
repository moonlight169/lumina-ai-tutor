# 🌟 Lumina AI Tutor (ลูมิน่า)

**ลูมิน่า (Lumina)** คือผู้ช่วยเสมือนจริง (AI VTuber) ประจำแผนกเทคโนโลยีคอมพิวเตอร์ วิทยาลัยเทคนิคกาฬสินธุ์
ผู้มาเยี่ยมชมพูดถามเป็นภาษาไทยได้เลย แล้วลูมิน่าจะตอบด้วยเสียง พร้อมขยับปากตัวละคร Live2D ใน VTube Studio แบบเรียลไทม์

ลูมิน่าตอบคำถามเกี่ยวกับแผนกได้ เช่น หลักสูตร ปวช./ปวส. รายชื่อคณะครู สถานที่ ห้องน้ำ Wi-Fi ผลงานของแผนก และการสมัครเรียน

---

## ✨ ความสามารถ

- 🎤 **ฟังเสียงภาษาไทย (STT)**: ใช้ `faster-whisper` กับโมเดล Thonburian Whisper large-v3 บน GPU และหยุดอัดเสียงเองเมื่อผู้พูดเงียบ
- 🧠 **คิดคำตอบด้วย LLM ในเครื่อง**: ใช้ [Ollama](https://ollama.com) กับโมเดล `gemma3:4b` พร้อม System Prompt ที่ใส่ข้อมูลแผนกไว้แล้ว
- 🔊 **พูดตอบ (TTS)**: ใช้ gTTS (ฟรี ไม่ต้องมี API key แต่ต้องต่ออินเทอร์เน็ต) และสลับไปใช้ ElevenLabs (`eleven_v3`) ได้
- 👄 **ขยับปาก (Lip-sync)**: วัดความดังของไฟล์เสียง แล้วส่งค่าไปที่ VTube Studio ผ่าน WebSocket API ให้ปากขยับตรงกับเสียงที่เล่น

## 🔄 การทำงาน

```
 ไมโครโฟน ──▶ STT (faster-whisper) ──▶ LLM (Ollama) ──▶ TTS (gTTS)
                                                            │
                                         ┌──────────────────┴──────────────────┐
                                         ▼                                     ▼
                                  เล่นเสียงทางลำโพง               Lip-sync ──▶ VTube Studio
                                         └────────── ทำงานพร้อมกัน (asyncio) ──────────┘
```

เมื่อเปิดโปรแกรม ระบบจะเชื่อมต่อ VTube Studio และ warm-up LLM ก่อน จากนั้นจะวนรับคำถามไปเรื่อยๆ จนกว่าผู้ใช้จะพูดคำว่า `exit`

## 📁 โครงสร้างโปรเจค

```
lumina-ai-tutor/
├── environment.yml        # Conda environment (Python 3.10 + PyTorch CUDA 12.1)
├── src/
│   ├── main.py            # ลูปหลัก: ฟัง → คิด → พูด + ขยับปาก
│   ├── stt_engine.py      # อัดเสียงจากไมค์ + ถอดความด้วย Whisper
│   ├── llm_handler.py     # เรียก Ollama + System Prompt ของลูมิน่า
│   ├── tts_engine.py      # สร้างเสียง (gTTS / ElevenLabs) และเล่นเสียง
│   ├── vtube_bridge.py    # คำนวณค่าปากจากไฟล์เสียงแล้วส่งไป VTS
│   ├── vts_client.py      # WebSocket client ของ VTube Studio API (auth + token)
│   └── async_pipeline.py  # (ยังว่าง: สำรองไว้สำหรับ pipeline แบบ streaming)
└── LICENSE
```

## 🧰 สิ่งที่ต้องมี

| รายการ | หมายเหตุ |
|---|---|
| NVIDIA GPU + CUDA 12.x | ค่าเริ่มต้นปรับไว้สำหรับ VRAM 6 GB (ทดสอบกับ RTX 4050): Whisper ใช้ `int8_float16` และ LLM แบ่งทำงานระหว่าง GPU กับ CPU |
| [Miniconda / Anaconda](https://docs.conda.io) | สำหรับสร้าง environment |
| [Ollama](https://ollama.com) | ต้องรันอยู่ที่ `http://localhost:11434` |
| [VTube Studio](https://denchisoft.com) | ต้องเปิด API ที่พอร์ต `8001` และมีโมเดล Live2D |
| อินเทอร์เน็ต | สำหรับ gTTS และการดาวน์โหลดโมเดลครั้งแรก |
| ElevenLabs API Key | ไม่บังคับ ใช้เมื่อต้องการเสียงจาก ElevenLabs |
| ไมโครโฟน + ลำโพง | |

## 🚀 การติดตั้ง

**1. Clone และสร้าง environment**

```bash
git clone https://github.com/moonlight169/lumina-ai-tutor.git
cd lumina-ai-tutor
conda env create -f environment.yml
conda activate lumina-ai
```

**2. ดาวน์โหลดโมเดล LLM**

```bash
ollama pull gemma3:4b
```

**3. (ไม่บังคับ) ใช้เสียงจาก ElevenLabs**

ข้ามขั้นตอนนี้ได้ถ้าใช้ gTTS ถ้าต้องการใช้ ElevenLabs ให้สร้างไฟล์ `src/.env`

```env
ELEVENLABS_API_KEY=your_elevenlabs_api_key
```

แล้วเปลี่ยน `tts.generate_gtts(...)` ใน `src/main.py` เป็น `tts.generate_audio(...)`

> `VTS_PLUGIN_TOKEN` ไม่ต้องใส่เอง โปรแกรมจะขอ token จาก VTube Studio แล้วเขียนลง `.env` ให้อัตโนมัติ
> ไฟล์ `.env` อยู่ใน `.gitignore` แล้ว **ห้าม commit ขึ้น Git**

**4. ตั้งค่า VTube Studio**

1. เปิด **Settings → Start API (allow plugins)** โดยใช้พอร์ต `8001`
2. สร้าง custom parameter ชื่อ **`AI_Mouth`** (ทำครั้งเดียว) โดยเปิด VTube Studio ค้างไว้ แล้วรันคำสั่งนี้ในโฟลเดอร์ `src/`

   ```bash
   python -c "import asyncio, vts_client as v; c=v.VTSClient(); run=asyncio.new_event_loop().run_until_complete; run(c.connect()); run(c.authenticate()); run(c.create_parameter('AI_Mouth')); run(c.close())"
   ```

   ถ้ามีหน้าต่าง Plugin Permissions ขึ้นมา ให้กด **Allow** เมื่อสำเร็จจะเห็น `ParameterCreationResponse`
3. ในหน้าตั้งค่าโมเดล หาแถวที่ **OUTPUT** เป็น `ParamMouthOpenY` แล้วตั้งค่าดังนี้
   - **INPUT** (ปุ่มบน): เลือก `AI_Mouth`
   - **OUTPUT** (ปุ่มล่าง): คงเป็น `ParamMouthOpenY`
   - ช่วง IN และ OUT: `0` ถึง `1`

## ▶️ การใช้งาน

```bash
cd src
python main.py
```

- รอให้ขึ้น `🎤 Listening...` แล้วพูดคำถามได้เลย พูดจบแล้วเงียบไว้สักครู่ ระบบจะส่งคำถามเอง
- พูดคำว่า **`exit`** หรือกด `Ctrl+C` เพื่อออกจากโปรแกรม
- ทดสอบ STT อย่างเดียวได้ด้วยคำสั่ง `python stt_engine.py`

> การรันครั้งแรกจะดาวน์โหลดโมเดล Whisper (ประมาณ 3 GB) ซึ่งอาจใช้เวลานานพอสมควร
> ส่วนการตอบครั้งแรกหลังเปิดโปรแกรมจะช้ากว่าปกติ เพราะต้องรอ Ollama โหลดโมเดล

## ⚙️ ปรับแต่ง

| สิ่งที่ปรับได้ | ไฟล์ | ค่า |
|---|---|---|
| ความไวไมค์ / เวลาเงียบที่ถือว่าพูดจบ | `stt_engine.py` | `SILENCE_THRESHOLD`, `SILENCE_DURATION` |
| โมเดล STT / ความละเอียดที่ใช้คำนวณ | `stt_engine.py` | `MODEL_SIZE`, `compute_type` |
| โมเดล LLM / ข้อมูลและบุคลิกของลูมิน่า | `llm_handler.py` | `model_name`, `system_prompt` |
| จำนวน layer ของ LLM บน GPU | `llm_handler.py` | `num_gpu` (ลดลงถ้า VRAM ไม่พอ เพิ่มได้ถ้า VRAM เหลือ) |
| เลือกระบบเสียงพูด | `main.py` | `generate_gtts` หรือ `generate_audio` (ElevenLabs) |
| เสียงของ ElevenLabs | `tts_engine.py` | `voice_id`, `model_id` |
| ความกว้างของการขยับปาก | `vtube_bridge.py` | ตัวคูณ `volume * 3.5` |

## 🛠️ แก้ปัญหาเบื้องต้น

- **`Connection Error` จาก LLM**: ตรวจว่า Ollama รันอยู่ และดาวน์โหลด `gemma3:4b` แล้ว
- **ตอบช้ามาก ค้างที่ `Processing...` หรือ LLM ขึ้น `Read timed out`**: มักเกิดจาก VRAM ไม่พอ ให้ปิดโปรแกรมอื่นที่ใช้ GPU หรือลด `num_gpu` ใน `llm_handler.py`
- **`ELEVENLABS_API_KEY not set`**: เกิดเมื่อเรียก `generate_audio` โดยไม่มี key ให้ใส่ key ใน `src/.env` หรือใช้ `generate_gtts` แทน
- **`VTS Connection Error`**: ตรวจว่าเปิด VTube Studio และเปิด API ที่พอร์ต 8001 แล้ว
- **ปากไม่ขยับ**: ตรวจว่าสร้าง `AI_Mouth` แล้ว และเลือกไว้ที่ช่อง **INPUT** (ค้นหาในช่อง OUTPUT จะไม่เจอ)
- **Error เรื่อง cuBLAS / cuDNN DLL**: โปรแกรมจะหา DLL จาก `torch/lib` และแพ็กเกจ `nvidia-cublas-cu12` / `nvidia-cudnn-cu12` ให้ตรวจว่ามีอย่างน้อยหนึ่งแหล่งใน environment
- **`WinError 4551: An Application Control policy has blocked this file`**: Smart App Control ของ Windows 11 บล็อก DLL ที่ไม่มีลายเซ็น ตรวจได้ที่ Windows Security → App & browser control (การปิดจะลดการป้องกันทั้งเครื่อง และ Windows บางเวอร์ชันเปิดกลับไม่ได้ง่ายๆ)
- **อ่านไฟล์ mp3 ไม่ได้**: ต้องมี `ffmpeg` (มีอยู่ใน `environment.yml` แล้ว)

## 📄 License

[MIT](LICENSE) © 2026 light
