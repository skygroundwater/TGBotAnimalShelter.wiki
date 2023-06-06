
Очко **Очко** _Очко_ `Очко` 
что?

И че это
--- 
***
``` java

public int process(List<Update> updates) {
        try {
            updates.stream()
                    .filter(Objects::nonNull)
                    .forEach(update ->
                    {
                        if (update.callbackQuery() == null) {
                            Message message = update.message();
                            Long chatId = message.chat().id();
                            String text = message.text();
                            switch (text) {
                                case "/start":
                                    sendStartMessage(chatId);
                                    break;
           
```