# CachyOS Terminal Özelleştirme Rehberi 🚀

CachyOS (Fish Shell + Starship) için hazırlanmış, üst satırı kapalı çerçeve olan ve komut girişini doğrudan `╰─❯` işaretinin yanından başlatan 2 satırlı minimalist terminal teması.

---

## 🛠 Kurulum

1. **Ayar dosyasını açın:**
   ```bash
   nano ~/.config/starship.toml
   ```

2. **Aşağıdaki kodu tamamen içine yapıştırın:**
   ```toml
   # Terminal şablonu: Üst çerçeve ve doğrudan 2. satırda başlayan komut girişi
   format = """
   [╭─ ](bold white)$directory$git_branch$git_status$fill$cmd_duration$time [─╮](bold white)
   [╰─❯ ](bold white)$character"""

   # Boşlukları otomatik kapatan üst çizgi
   [fill]
   symbol = "─"
   style = "bold white"

   # Geçen süre ayarı (Kum saati sürenin solundadır)
   [cmd_duration]
   min_time = 500
   format = " [⏳$duration]($style) "
   style = "yellow bold"

   # Saat göstergesi
   [time]
   disabled = false
   format = " [ $time]($style)"
   style = "cyan bold"
   time_format = "%T"

   # Dosya yolu / Klasör konumu
   [directory]
   format = "[$path](bold blue) "
   truncation_length = 8
   fish_style_pwd_dir_length = 0

   # Komut imleci entegrasyonu
   [character]
   success_symbol = ""
   error_symbol = ""
   ```

3. **Kaydedip çıkın:** `Ctrl + O` -> `Enter` -> `Ctrl + X`

4. **Değişiklikleri uygulayın:**
   ```bash
   source ~/.config/fish/config.fish
   ```

---

## 📝 Görünüm

```text
╭─ ~ ─────────────────────────────────────────────────────────────────── ⏳2s [ 07:26:00] ─╮
╰─❯ sleep 2
```
