# Решение проблем

## Приложение не запускается

### "MeetingRecorder is damaged and can't be opened"
Выполни в Terminal:
```bash
xattr -cr /Applications/MeetingRecorder.app
```
Затем попробуй открыть снова.

### "MeetingRecorder cannot be opened because it is from an unidentified developer"
1. Нажми правой кнопкой на приложении
2. Выбери "Open"
3. В диалоге нажми "Open"

---

## Проблемы с записью

### Записывается только мой голос, собеседника не слышно
Нужно дать разрешение на Screen Recording:
1. System Settings → Privacy & Security → Screen Recording
2. Включи MeetingRecorder
3. **Перезапусти приложение**

### Запись не начинается автоматически
1. Проверь Settings → включено ли "Show recording prompt" или "Auto-start recording"
2. Убедись, что используешь поддерживаемое приложение для звонков

### Плохое качество записи
Проверь, что микрофон работает корректно в System Settings → Sound → Input.

---

## Проблемы с транскрипцией

### "Transcription limit reached"
Бесплатный лимит — 5 транскрипций в месяц. Дата сброса показана в Settings → Transcription.

### Транскрипция пустая или некорректная
- Убедись, что в записи есть речь
- Проверь качество аудио
- Попробуй транскрибировать другую запись

### Транскрипция зависла
Для длинных записей транскрипция может занять несколько минут. Если зависло больше 5 минут — проверь интернет и попробуй снова.

---

## Другие проблемы

### Приложение не появляется в menu bar
1. Проверь, что приложение запущено (Activity Monitor → MeetingRecorder)
2. Попробуй перезапустить приложение
3. Проверь, не скрыта ли иконка (если много иконок в menu bar)

### Как полностью удалить приложение?
1. Удали `/Applications/MeetingRecorder.app`
2. Удали настройки: `~/Library/Preferences/com.meetingrecorder.app.plist`
3. Записи в `~/Documents/MeetingRecordings/` можно оставить или удалить

---

Проблема не решена? [Создай issue](https://github.com/emishin/meetingrecorder-updates/issues/new?template=bug_report.md) с описанием проблемы.
