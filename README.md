# 6-Bit Ortak Veri Yolu (BUS) Tabanlı Basit Bilgisayar Mimarisi

**Bilgisayar Mimarisi (BIL309)** dersi uygulama ödevi. Mano'nun temel bilgisayar organizasyonu esas alınarak **Logisim-evolution v5.1.0** ortamında tasarlanan bu sistem; 6-bit sözcük uzunluğuna, `16 × 6` bit RAM belleğe, `8×1` çoklayıcı (MUX) tabanlı ortak veri yoluna, donanımsal kontrol birimine (*Hardwired Control Unit*) ve 6-bit aritmetik-mantık birimine (*ALU*) sahip tek akümülatörlü (*Single-Accumulator*) bir işlemci mimarisidir.

---

## Mimari ve Sistem Özellikleri

| Özellik | Değer / Açıklama |
|---|---|
| **Sözcük (Word) Uzunluğu** | 6 bit |
| **Ana Bellek (RAM)** | `16 × 6` bit (`4-bit` adres: `0x0`–`0xF`, `6-bit` veri, eşzamansız okuma `asyncread=true`, yükselen kenar yazma) |
| **Komut Formatı** | 6 bit — `[5:4]` **Opcode** (2 bit), `[3:0]` **Adres** (4 bit) |
| **CPU Organizasyonu** | Tek akümülatörlü (*AC*) yapı, `8×1` (6-bit) MUX tabanlı ortak veri yolu (*Common BUS*) |
| **Kontrol Birimi** | Donanımsal (*Hardwired*) — `3-bit` sıra sayıcısı (`SC`), `3×8` zamanlama çözücüsü (`T0`–`T4`), `2×4` komut çözücüsü (`D0`–`D3`) |
| **Tetikleme ve Sıfırlama** | Ortak yükselen kenar `CLK` ve tüm saklayıcıları eşzamansız sıfırlayan ortak `RESET` hattı |

### Saklayıcılar (Registers)

| Saklayıcı | Genişlik | Görevi |
|---|---|---|
| **`PC`** (*Program Counter*) | 4 bit | Yürütülecek sıradaki komutun bellek adresini tutar (`INR_PC = 1` iken `PC <- PC + 1`). |
| **`AR`** (*Address Register*) | 4 bit | RAM adres girişini sürer; ortak veri yolunun alt 4 bitinden (`BUS[3:0]`) yüklenir. |
| **`IR`** (*Instruction Register*) | 6 bit | Bellekten okunan komutu tutar; üst 2 biti (`IR[5:4]`) `IR_OP` olarak kontrol birimine gider. |
| **`DR`** (*Data Register*) | 6 bit | Bellekten okunan işleneni (*operand*) geçici olarak tutar ve `ALU` girişini besler. |
| **`AC`** (*Accumulator*) | 6 bit | Aritmetik ve veri transfer işlemlerinin ana işlemci saklayıcısıdır; yalnızca `ALU` çıkışından yüklenir. |
| **`SC`** (*Sequence Counter*) * | 3 bit | `Control_Unit` içinde yer alır; her saat darbesinde artarak `T0`–`T4` zamanlama adımlarını üretir, komut sonunda `CLR_SC` ile sıfırlanır. |

*: `SC`, ödev metninde listelenen 5 kullanıcı saklayıcısının (`PC`, `AR`, `IR`, `DR`, `AC`) dışında, **`Control_Unit` içinde çalışan 3 bitlik bir yardımcı zamanlama sayacıdır**.

* **Görevi:** Komut döngüsünün hangi adımında olunduğunu sayarak `3×8 Decoder` üzerinden `T0`–`T4` zamanlama sinyallerini üretir.
* **Nasıl çalışır:** Her saat (`CLK`) darbesinde 1 artar (`000 → 001 → 010 → ...`). `T0`–`T2` adımlarında komut getirme ve çözme (Fetch & Decode) işlemleri ortak yapılır.
* **Sıfırlanma (`CLR_SC`):** Her komut kendi yürütme adımını bitirdiğinde (`CLR` ve `STORE` için `T3`, `LOAD` ve `ADD` için `T4`) `CLR_SC` sinyali aktif olur ve bir sonraki saat darbesinde `SC ← 0` yapılarak döngü yeniden `T0`'dan başlatılır.

---

## Komut Formatı ve Komut Seti (ISA)

Her bellek sözcüğündeki 6-bitlik komut iki alana ayrılır:

```text
  Bit 5   Bit 4 │ Bit 3   Bit 2   Bit 1   Bit 0
┌───────────────┼───────────────────────────────┐
│  Opcode (2b)  │          Adres (4b)           │
└───────────────┴───────────────────────────────┘
      IR_OP                 0x0 – 0xF
```

| Opcode (`IR[5:4]`) | Çözücü Çıkışı | Mnemonic | Adresleme Modu | Mikro-İşlem / Semantik (RTL) | Açıklama |
|---|---|---|---|---|---|
| `00` | `D0` | `CLR` | İmalı (*Implied*) | `AC <- 0` | Akümülatörü sıfırlar (`0x00`). |
| `01` | `D1` | `LOAD M` | Doğrudan (*Direct*) | `DR <- M[AR]`, `AC <- DR` | `M` adresindeki veriyi `DR` üzerinden `AC`'ye yükler. |
| `10` | `D2` | `ADD M` | Doğrudan (*Direct*) | `DR <- M[AR]`, `AC <- AC + DR` | `M` adresindeki veriyi `AC` ile toplayıp sonucu `AC`'ye yazar. |
| `11` | `D3` | `STORE M` | Doğrudan (*Direct*) | `M[AR] <- AC` | `AC` saklayıcısının içeriğini `M` bellek adresine yazar. |

---

## Ortak Veri Yolu (Common BUS) Yapısı

Saklayıcılar ve bellek arasındaki veri aktarımı, 3 seçim bitli (`BUS_SEL = S2 S1 S0`) ve 6 veri bitli `8×1` **Multiplexer** üzerinden gerçekleştirilir:

| `BUS_SEL` (`S2 S1 S0`) | Giriş No | Veri Kaynağı | Açıklama |
|---|---|---|---|
| `010` | `2` | `PC_out_6` | 4-bit `PC` çıkışının `4 -> 6` sıfır genişletici (*Zero Bit Extender*) ile 6 bite tamamlanmış hali |
| `100` | `4` | `AC_out` | 6-bit `AC` saklayıcısı çıkışı (`STORE` komutu sırasında belleğe yazılacak veri) |
| `101` | `5` | `IR_out` | 6-bit `IR` çıkışı (`T2` adımında alt 4 bit olan adres alanını `AR`'ye aktarmak için) |
| `111` | `7` | `RAM` Çıkışı | `M[AR]` bellek verisi (`T1`'de komut getirme, `T3`'te işlenen okuma için) |
| `000, 001, 011, 110` | `0, 1, 3, 6` | `0x00` (Sabit) | Boş zaman adımlarında ortak yolun tanımsız (*floating*) kalmaması için sabit sıfıra bağlanmıştır |

---

## Komut Çevrimi ve Mikro-İşlem Zamanlaması

Her komut; **Getirme (*Fetch*: `T0`, `T1`)**, **Çözme (*Decode*: `T2`)** ve **Yürütme (*Execute*: `T3`, gerekirse `T4`)** adımlarından oluşur:

| Zaman / Koşul | Aşama | Mikro-İşlemler (RTL) | Aktif Kontrol Sinyalleri |
|---|---|---|---|
| **`T0`** | Fetch | `AR <- PC` | `BUS_SEL = 010`, `LD_AR = 1` |
| **`T1`** | Fetch | `IR <- M[AR]`, `PC <- PC + 1` | `Read = 1`, `BUS_SEL = 111`, `LD_IR = 1`, `INR_PC = 1` |
| **`T2`** | Decode | `D0..D3 <- Decode(IR[5:4])`, `AR <- IR[3:0]` | `BUS_SEL = 101`, `LD_AR = 1` |
| **`D0 · T3`** (`CLR`) | Execute | `AC <- 0`, `SC <- 0` | `D2_out = 0`, `D1_out = 0`, `LD_AC = 1`, `CLR_SC = 1` |
| **`D1 · T3`** (`LOAD`) | Execute | `DR <- M[AR]` | `Read = 1`, `BUS_SEL = 111`, `LD_DR = 1` |
| **`D1 · T4`** (`LOAD`) | Execute | `AC <- DR`, `SC <- 0` | `D1_out = 1`, `D2_out = 0`, `LD_AC = 1`, `CLR_SC = 1` |
| **`D2 · T3`** (`ADD`) | Execute | `DR <- M[AR]` | `Read = 1`, `BUS_SEL = 111`, `LD_DR = 1` |
| **`D2 · T4`** (`ADD`) | Execute | `AC <- AC + DR`, `SC <- 0` | `D2_out = 1`, `D1_out = 0`, `LD_AC = 1`, `CLR_SC = 1` |
| **`D3 · T3`** (`STORE`) | Execute | `M[AR] <- AC`, `SC <- 0` | `BUS_SEL = 100`, `Write = 1`, `CLR_SC = 1` |

---

## Devre Tasarımı ve Alt Birimler

### 1. Ana Devre (`main`)

![Ana Devre (main)](main.png)

Ana devrede `16×6` RAM, `8×1` MUX ortak veri yolu, beş saklayıcı (`PC`, `AR`, `IR`, `DR`, `AC`), `PC + 1` için 4-bit tam toplayıcı (`Adder`), `PC` için `4 -> 6` `Bit Extender`, `BUS -> AR` alt 4-bit `Splitter`, `IR -> IR_OP` üst 2-bit `Splitter` ile `ALU` ve `Control_Unit` alt devreleri tünel (*tunnel*) etiketleriyle birbirine bağlanmıştır.

### 2. Donanımsal Kontrol Birimi (`Control_Unit`)

![Kontrol Birimi (Control_Unit)](Control_Unit.png)

`LOAD` (`D1`) ve `ADD` (`D2`) komutlarının bellek okuma ve yürütme zamanlamaları ortak olduğundan `D12 = D1 + D2` ara sinyali tanımlanmış ve kontrol kapıları aşağıdaki Boole denklemleriyle gerçeklenmiştir:

- `LD_AR = T0 + T2`
- `LD_IR = T1`
- `INR_PC = T1`
- `LD_DR = (D1 + D2) · T3`
- `Read = T1 + LD_DR = T1 + (D1 + D2) · T3`
- `Write = D3 · T3`
- `D1_out = D1 · T4`
- `D2_out = D2 · T4`
- `LD_AC = D0 · T3 + (D1 + D2) · T4`
- `CLR_SC = (D0 + D3) · T3 + (D1 + D2) · T4`
- **Ortak Yol Seçim Bitleri (`BUS_SEL = S2 S1 S0`):**
  - `S2 = T2 + Read + Write`
  - `S1 = T0 + Read`
  - `S0 = T2 + Read`

### 3. Aritmetik Mantık Birimi (`ALU`)

![Aritmetik Mantık Birimi (ALU)](ALU.png)

`ALU` alt devresi `AC_in` ve `DR_in` girişlerini toplayan 6-bit paralel toplayıcı (`Adder`, `Cin = 0`) ile `AC`'ye yüklenecek sonucu seçen `4×1` (6-bit) çoklayıcıdan oluşur:

| Seçim (`D2_out D1_out`) | Seçilen Giriş | İşlem | İlgili Komut ve Adım |
|---|---|---|---|
| `00` | `0x00` | `ALU_out = 0` | `CLR` (`D0 · T3`) |
| `01` | `DR` | `ALU_out = DR` | `LOAD M` (`D1 · T4`) |
| `10` | `Adder` | `ALU_out = (AC + DR) mod 64` | `ADD M` (`D2 · T4`) |
| `11` | `0x00` | Kullanılmaz | — |

---

## Uygulama Senaryosu (Test Programı)

**Senaryo:** Belleğin `0x0` adresinde bulunan `A` sayısı ile `0x1` adresinde bulunan `B` sayısını toplayıp elde edilen sonucu `0x2` adresine yazmak.

Örnek olarak `A = 13` (`001101`₂ = `0x0D`) ve `B = 22` (`010110`₂ = `0x16`) seçildiğinde beklenen toplam `A + B = 35` (`100011`₂ = `0x23`) değeridir. İlk üç adres (`0x0`–`0x2`) veriler için ayrıldığından makine programı `0x3` adresinden başlatılır:

### Bellek Yerleşimi (Veri + Komutlar)

| Bellek Adresi | Alan Türü | Sembolik İçerik | 6-Bit İkili | Hex | Açıklama |
|---|---|---|---|---|---|
| `0x0` | Veri (`A`) | `13` | `00_1101` | `0x0D` | Toplanacak birinci sayı (`A`) |
| `0x1` | Veri (`B`) | `22` | `01_0110` | `0x16` | Toplanacak ikinci sayı (`B`) |
| `0x2` | Veri (`Sonuç`) | `0` → `35` | `00_0000` → `10_0011` | `0x00` → `0x23` | Toplam sonucunun yazılacağı adres |
| `0x3` | Komut 1 | `CLR` | `00_0000` | `0x00` | `AC <- 0` (Akümülatörü temizle) |
| `0x4` | Komut 2 | `LOAD 0x0` | `01_0000` | `0x10` | `AC <- M[0x0]` (`AC = 13`) |
| `0x5` | Komut 3 | `ADD 0x1` | `10_0001` | `0x21` | `AC <- AC + M[0x1]` (`AC = 13 + 22 = 35`) |
| `0x6` | Komut 4 | `STORE 0x2` | `11_0010` | `0x32` | `M[0x2] <- AC` (`M[0x2] = 35`) |

### Adım Adım Yürütme ve Saklayıcı Değişim Tablosu

`RESET` uygulandıktan sonra başlangıçta `PC = 0x3` olarak ayarlanır. Her yükselen `CLK` kenarı sonunda saklayıcıların ve `M[0x2]` bellek hücresinin aldığı değerler aşağıda gösterilmiştir:

| Saat Darbesi | Aktif Adım | İşlenen Komut | Mikro-İşlem | `PC` | `AR` | `IR` | `DR` | `AC` | `M[0x2]` | Sonraki `SC` |
|---|---|---|---|---|---|---|---|---|---|---|
| Başlangıç | — | — | `RESET`, `PC <- 0x3` | `0x3` | `0x0` | `0x00` | `0x00` | `0x00` | `0x00` | `0` (`T0`) |
| 1 | `T0` | `CLR` | `AR <- PC` | `0x3` | `0x3` | `0x00` | `0x00` | `0x00` | `0x00` | `1` (`T1`) |
| 2 | `T1` | `CLR` | `IR <- M[0x3]`, `PC <- PC + 1` | `0x4` | `0x3` | `0x00` | `0x00` | `0x00` | `0x00` | `2` (`T2`) |
| 3 | `T2` | `CLR` | `AR <- IR[3:0]` (`D0 = 1`) | `0x4` | `0x0` | `0x00` | `0x00` | `0x00` | `0x00` | `3` (`T3`) |
| 4 | `T3` | `CLR` | `AC <- 0`, `SC <- 0` | `0x4` | `0x0` | `0x00` | `0x00` | `0x00` | `0x00` | `0` (`T0`) |
| 5 | `T0` | `LOAD 0x0` | `AR <- PC` | `0x4` | `0x4` | `0x00` | `0x00` | `0x00` | `0x00` | `1` (`T1`) |
| 6 | `T1` | `LOAD 0x0` | `IR <- M[0x4]`, `PC <- PC + 1` | `0x5` | `0x4` | `0x10` | `0x00` | `0x00` | `0x00` | `2` (`T2`) |
| 7 | `T2` | `LOAD 0x0` | `AR <- IR[3:0]` (`D1 = 1`) | `0x5` | `0x0` | `0x10` | `0x00` | `0x00` | `0x00` | `3` (`T3`) |
| 8 | `T3` | `LOAD 0x0` | `DR <- M[0x0]` (`0x0D`) | `0x5` | `0x0` | `0x10` | `0x0D` | `0x00` | `0x00` | `4` (`T4`) |
| 9 | `T4` | `LOAD 0x0` | `AC <- DR`, `SC <- 0` | `0x5` | `0x0` | `0x10` | `0x0D` | `0x0D` | `0x00` | `0` (`T0`) |
| 10 | `T0` | `ADD 0x1` | `AR <- PC` | `0x5` | `0x5` | `0x10` | `0x0D` | `0x0D` | `0x00` | `1` (`T1`) |
| 11 | `T1` | `ADD 0x1` | `IR <- M[0x5]`, `PC <- PC + 1` | `0x6` | `0x5` | `0x21` | `0x0D` | `0x0D` | `0x00` | `2` (`T2`) |
| 12 | `T2` | `ADD 0x1` | `AR <- IR[3:0]` (`D2 = 1`) | `0x6` | `0x1` | `0x21` | `0x0D` | `0x0D` | `0x00` | `3` (`T3`) |
| 13 | `T3` | `ADD 0x1` | `DR <- M[0x1]` (`0x16`) | `0x6` | `0x1` | `0x21` | `0x16` | `0x0D` | `0x00` | `4` (`T4`) |
| 14 | `T4` | `ADD 0x1` | `AC <- AC + DR`, `SC <- 0` | `0x6` | `0x1` | `0x21` | `0x16` | `0x23` | `0x00` | `0` (`T0`) |
| 15 | `T0` | `STORE 0x2` | `AR <- PC` | `0x6` | `0x6` | `0x21` | `0x16` | `0x23` | `0x00` | `1` (`T1`) |
| 16 | `T1` | `STORE 0x2` | `IR <- M[0x6]`, `PC <- PC + 1` | `0x7` | `0x6` | `0x32` | `0x16` | `0x23` | `0x00` | `2` (`T2`) |
| 17 | `T2` | `STORE 0x2` | `AR <- IR[3:0]` (`D3 = 1`) | `0x7` | `0x2` | `0x32` | `0x16` | `0x23` | `0x00` | `3` (`T3`) |
| 18 | `T3` | `STORE 0x2` | `M[0x2] <- AC`, `SC <- 0` | `0x7` | `0x2` | `0x32` | `0x16` | `0x23` | **`0x23`** | `0` (`T0`) |

18. saat darbesi sonunda `M[0x2]` adresine `0x23` (`35`₁₀ = `13 + 22`) değeri yazılmış ve `SC` sayıcısı `0` durumuna dönmüştür.

---

## Dikkat Edilmesi Gereken Tasarım Detayları

- **Eşzamansız Bellek Okuma (`asyncread = true`):** `T0` adımını bitiren yükselen saat kenarında `AR <- PC` güncellenir ve hemen başlayan `T1` adımında `IR <- M[AR]` okunur (benzer şekilde `T2` sonunda `AR <- IR[3:0]` güncellenir, `T3`'te `DR <- M[AR]` okunur). Bellek çıkışının ek bir saat kenarı beklemeden aynı çevrim içinde ortak veri yolunda hazır olması için RAM bileşeninde *Asynchronous read* aktiftir. Belleğe yazma (`STORE`) işlemi ise `CLK` yükselen kenarında eşzamanlı gerçekleşir.
- **Başlangıç `PC` Ayarı (`0x3`):** Von Neumann yapısındaki tek bellekte `0x0`, `0x1` ve `0x2` adresleri veri alanı olarak kullanıldığından ve 4 komutluk kümede dallanma (`JMP`) veya durdurma (`HLT`) komutu yer almadığından, `RESET` sonrasında simülasyon başlatılırken `PC` saklayıcısına *Poke Tool* ile `0x3` başlangıç adresi verilir; 18. saat darbesi sonunda (`PC = 0x7`, `SC = 0`) saat durdurulur.
- **6-Bit Taşma Davranışı:** İşaretsiz tam sayılarda toplamın `63` (`0x3F`) değerini aşmaması gerekir (`A + B <= 63`); aşması durumunda 6-bit toplayıcı mod 64 aritmetiği uygular.

---

## Kurulum ve Simülasyonu Çalıştırma

1. **[Logisim-evolution v5.1.0](https://github.com/logisim-evolution/logisim-evolution/releases)** (veya uyumlu güncel sürüm) ile `6bit_bilgisayar.circ` dosyasını açın.
2. `main` devresindeki **RAM** bloğuna sağ tıklayıp **Edit Contents...** seçeneğini açın (veya aşağıdaki içeriği `program.hex` adıyla kaydedip **Load Image...** ile yükleyin):

   ```text
   v2.0 raw
   0d 16 00 00 10 21 32
   ```

3. Sol araç çubuğundan **Poke Tool** (El simgesi) aracını seçin:
   - `RESET` girişini `1` yapıp tekrar `0` konumuna alarak tüm saklayıcıları sıfırlayın.
   - `PC` saklayıcısının içindeki değere tıklayıp klavyeden `3` yazarak başlangıç adresini `0x3` yapın.
4. `CLK` pinine tıklayarak (veya `Simulate -> Manual Tick Full Cycle` / `Ctrl+T` kısayoluyla) devreyi adım adım tetikleyin; her adımda `Control_Unit` üzerindeki `T_state` (`SC`) probunu, saklayıcı değerlerini ve 18. yükselen kenarda RAM'in `0x2` adresinin `23` (`35`₁₀) olarak güncellendiğini gözlemleyin.

---

## Depo İçeriği

| Dosya | Açıklama |
|---|---|
| `6bit_bilgisayar.circ` | Logisim-evolution v5.1.0 devre dosyası (`main`, `Control_Unit` ve `ALU` alt devrelerini içerir) |
| `main.png` | Ana devre (`main`) şeması ekran görüntüsü |
| `Control_Unit.png` | Donanımsal kontrol birimi (`Control_Unit`) şeması ekran görüntüsü |
| `ALU.png` | Aritmetik mantık birimi (`ALU`) şeması ekran görüntüsü |
| `README.md` | Proje mimari dokümantasyonu ve uygulama senaryosu yürütme rehberi |

---
---

**Ödev Sunum ve Proje Raporu:** [Basit 6-Bit Bilgisayar Mimarisi Tasarımı ve Simülasyonu - Proje Raporu (PDF)](./Basit%206-Bit%20Bilgisayar%20Mimarisi%20Tasar%C4%B1m%C4%B1%20ve%20Sim%C3%BClasyonu%20-%20Proje%20Raporu.pdf)
