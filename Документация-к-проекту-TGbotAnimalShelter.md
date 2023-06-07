_*Эта документация описывает далеко не весь функционал и архитектуру данного проекта. Так как проект все еще находится на стадии разработки информация по нему постепенно будет обновляться_
___

# Содержание: 
  1. **[Описание проекта.](#project-description)**
  2. **[Функционал.](#functional)**
     - **[Определение запроса по команде /start](#query-Definition)**
     - **[Консультация с новым пользователем](#new-user-consultation)**
     - **[Консультация с потенциальным хозяином животного из приюта](#new-user-consultation2)**
     - **[Ведение питомца](#keeping-a-pet)**

### Development tools:
* IntelliJ IDEA
* Java 17
* org.springframework.boot 3.1.0
* com.github.pengrad 6.5.0
* org.springframework.data 3.1.0
* org.liquibase 4.20.0
* org.junit.jupiter 5.9.3
* Build with org.apache.maven
<a name="project-description"></a>
## Описание проекта. 

Главная цель - создание телеграмм-бота, который сможет отвечать на популярные вопросы людей о том, что нужно знать и уметь, чтобы забрать животное из приюта.

Также волонтеры приюта в течение месяца просят новых хозяев присылать ежедневный отчет о том, как животное приспосабливается к новой обстановке. Эту часть работы заказчик тоже попросил передать боту.

<a name="project-description"></a>
## Функционал.

_*Забегая вперед_

Все входящие через взаимодействие с кнопками запросы от пользователя прогоняются через метод _**callbackQueryCheck (CallbackQuery callbackQuery)**_, который производит реализацию метода по соответствующему запросу и выглядит так: 
``` java
private void callbackQueryCheck(CallbackQuery callbackQuery) {
        Shelter dogShelter = dogsService.getShelter();
        Shelter catShelter = catsService.getShelter();

        String dogShelterName = dogShelter.getName();
        String catShelterName = catShelter.getName();

        String data = callbackQuery.data();
        Long id = callbackQuery.from().id();

        if ("back".equals(data)) sendStartMessage(id);

        if ("cat_shelter".equals(data)) shelterMenu(id, catShelter);
        if ("dog_shelter".equals(data)) shelterMenu(id, dogShelter);

        if ((dogShelterName + "_shelter_info").equals(data)) part1.part1(id, dogShelter);
        if ((catShelterName + "_shelter_info").equals(data)) part1.part1(id, catShelter);

        if ((dogShelterName + "_info").equals(data)) part1.shelterInfo(id, dogShelter);
        if ((catShelterName + "_info").equals(data)) part1.shelterInfo(id, catShelter);

        if ((dogShelterName + "_hours").equals(data)) part1.shelterWorkingHours(id, dogShelter);
        if ((catShelterName + "_hours").equals(data)) part1.shelterWorkingHours(id, catShelter);

        if ((dogShelterName + "_pass").equals(data)) part1.shelterPass(id, dogShelter);
        if ((catShelterName + "_pass").equals(data)) part1.shelterPass(id, catShelter);

        if ((dogShelterName + "_safety").equals(data)) part1.shelterSafety(id, dogShelter);
        if ((catShelterName + "_safety").equals(data)) part1.shelterSafety(id, catShelter);

        if ((dogShelterName + "_contacts").equals(data)) sendMessageToTakeName(id, dogShelter);
        if ((catShelterName + "_contacts").equals(data)) sendMessageToTakeName(id, catShelter);

        if ((dogShelterName + "_shelter_consultation").equals(data)) part2.part2(id, dogShelter);
        if ((catShelterName + "_shelter_consultation").equals(data)) part2.part2(id, catShelter);

        if ((dogShelterName + "_acquaintance").equals(data)) part2.acquaintanceWithPet(id, dogShelter);
        if ((catShelterName + "_acquaintance").equals(data)) part2.acquaintanceWithPet(id, catShelter);

        if ((dogShelterName + "_documents").equals(data)) part2.documentsForPetOwner(id, dogShelter);
        if ((catShelterName + "_documents").equals(data)) part2.documentsForPetOwner(id, catShelter);

        if ((dogShelterName + "_transportation").equals(data)) part2.transportation(id, dogShelter);
        if ((catShelterName + "_transportation").equals(data)) part2.transportation(id, catShelter);

        if ((dogShelterName + "_little").equals(data)) part2.homeForLittlePet(id, dogShelter);
        if ((catShelterName + "_little").equals(data)) part2.homeForLittlePet(id, catShelter);

        if ((dogShelterName + "_adult").equals(data)) part2.homeForAdultPet(id, dogShelter);
        if ((catShelterName + "_adult").equals(data)) part2.homeForAdultPet(id, catShelter);

        if ((dogShelterName + "_restricted").equals(data)) part2.homeForRestrictedPet(id, dogShelter);
        if ((catShelterName + "_restricted").equals(data)) part2.homeForRestrictedPet(id, catShelter);

        if ((dogShelterName + "_reasons_for_refusal").equals(data)) part2.reasonsForRefusal(id, dogShelter);
        if ((catShelterName + "_reasons_for_refusal").equals(data)) part2.reasonsForRefusal(id, catShelter);

        if ((dogShelterName + "_report").equals(data)) startReportFromPetOwner(id, dogShelter);
        if ((catShelterName + "_report").equals(data)) startReportFromPetOwner(id, catShelter);

        if ("first_meeting".equals(data)) part2.firstMeetingWithDog(id, dogShelter);
    }
```
<a name="query-Definition"></a>
### 1. Определение запроса по команде /start

*Это входная точка общения бота с пользователем.*

- Бот приветствует нового пользователя, рассказывает о себе и просит пользователя выбрать приют:
    - Приют для кошек
    - Приют для собак
 
  Выбрать оба приюта нельзя.

_реализация в методе **process** выглядит следующим образом:_
``` java
 @Override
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
                            String preFix = text.split(" ")[0];
                            String info = text.substring(preFix.length() - 1);
                            if (contactsRequest) {
                                contactsRequestBlock(chatId, preFix, info);
                            }
                            if (reportRequest) {
                                reportFromPetOwnerBlock(chatId, preFix, message);
                            } else switch (text) {
                                case "/start" -> {
                                    savePotentialPetOwner(update);
                                    sendStartMessage(chatId);
                                }
                                default ->
                                        sendMessage(chatId, "Бот не может корректно прочесть ваше сообщение. Повторите снова");
                            }
                        } else {
                            callbackQueryCheck(update.callbackQuery());
                        }
                    });
        } catch (Exception e) {
            logger.error(e.getMessage(), e);
        }
        return UpdatesListener.CONFIRMED_UPDATES_ALL;
    }
```
_где **sendStartMessage(chatId)** и **savePotentialPetOwner(update)**:_
``` java
// Выводит приветсвенное сообщение и кнопки для выбора одного из приютов.
private void sendStartMessage(Long chatId) {
        SendMessage sendMessage = new SendMessage(chatId,
                "Здравствуйте! Вас приветсвует сеть приютов для животных города Астаны. \n" +
                        "На данном этапе вы будете взимодействовать с нашим ботом. Выберите к какому приюту вы бы хотели обратиться");
        sendMessage.replyMarkup(new InlineKeyboardMarkup(
                new InlineKeyboardButton("Приют для собак ").callbackData("dog_shelter"),
                new InlineKeyboardButton("Приют для кошек ").callbackData("cat_shelter")));
        sendResponse(sendMessage);
    }

// Сохраняет пользователя в базу данных как потенциального опекуна для животного.
private void savePotentialPetOwner(Update update) {
        Message message = update.message();
        Chat chat = message.chat();
        try {
            petOwnersService.findPetOwnerById(chat.id());
        } catch (NotFoundInDataBaseException e) {
            petOwnersService.savePetOwnerToDB(new PetOwner(chat.id(), chat.firstName(), chat.lastName(),
                    chat.username(), LocalDateTime.now(), false));
        }
    }
```
- Далее, при выборе одного из приютов, бот выдает меню на выбор, с каким запросом пришел пользователь:
    - Узнать информацию о приюте
    - Как взять животное из приюта
    - Прислать отчет о питомце
    - Позвать волонтера
- Если ни один из вариантов не подходит, то бот может позвать волонтера.
- Если пользователь уже обращался к боту ранее, то новое обращение начинается с выбора приюта, о котором пользователь
  хочет узнать.

_реализация:_
``` java
// Сама менюшка
private void shelterMenu(Long chatId, Shelter shelter) {
        SendMessage sendMessage = null;
        String shelterName = shelter.getName();
        if (shelter.getShelterType().equals(ShelterType.DOGS_SHELTER)) {
            sendMessage = new SendMessage(chatId, "Это приют для собак " + shelterName);
            sendMessage.replyMarkup(shelterMenuMarkup(shelter));
        } else if (shelter.getShelterType().equals(ShelterType.CATS_SHELTER)) {
            sendMessage = new SendMessage(chatId, "Это приют для кошек " + shelterName);
            sendMessage.replyMarkup(shelterMenuMarkup(shelter));
        }
        sendResponse(sendMessage);
    }

// Кнопки
private InlineKeyboardMarkup shelterMenuMarkup(Shelter shelter) {
        String shelterName = shelter.getName();
        return new InlineKeyboardMarkup(
                new InlineKeyboardButton("Узнать информацию о приюте").callbackData(shelterName + "_shelter_info"))
                .addRow(new InlineKeyboardButton("Как взять животное из приюта").callbackData(shelterName + "_shelter_consultation"))
                .addRow(new InlineKeyboardButton("Прислать отчет о питомце").callbackData(shelterName + "_report"))
                .addRow(new InlineKeyboardButton("Позвать волонтера").url("https://t.me/Anton_Ryabinin"));
    }
```
Вызов волонтера на данном этапе перекидывает в личные сообщения одного из доступных волонтеров (пока что только одного).

<a name="new-user-consultation"></a>
### 2. Консультация с новым пользователем**

*На данном этапе бот должен давать вводную информацию о приюте: где он находится, как и когда работает, какие правила
пропуска на территорию приюта, правила нахождения внутри и общения с животным. Функционал приюта для кошек и для собак
идентичный, но информация внутри будет разной, так как приюты находятся в разном месте и у них разные ограничения и
правила нахождения с животными.*

- Бот приветствует пользователя.
``` java
// Приветственное сообщение при нажатии кнопки "Узнать информацию о приюте", которое сопровождается следующим набором кнопок из метода part1Markup (Shelter shelter)

public void part1(Long chatId, Shelter shelter) {
        sendResponse(sendMessagePart1(chatId, "Здравствуйте!", part1Markup (Shelter shelter)));
    }

private InlineKeyboardMarkup part1Markup(Shelter shelter) {
        String shelterName = shelter.getName();
        return new InlineKeyboardMarkup(
                new InlineKeyboardButton("О приюте").callbackData(shelterName + "_info"),
                new InlineKeyboardButton("Адрес, время работы").callbackData(shelterName + "_hours")
        ).addRow(new InlineKeyboardButton("Пропуск в приют").callbackData(shelterName + "_pass"),
                        new InlineKeyboardButton("Техника безопасности").callbackData(shelterName + "_safety")
                ).addRow(new InlineKeyboardButton("Ваши контакты для связи").callbackData(shelterName + "_contacts"),
                        new InlineKeyboardButton("Волонтер").url("https://t.me/Anton_Ryabinin"))
                .addRow(new InlineKeyboardButton("Назад к выбору приюта").callbackData("back"));
    }

```
- Бот может рассказать о приюте.
``` java
// При выборе "О приюте".
public void shelterInfo(Long id, Shelter shelter) {
        sendResponse(sendMessagePart1(id, shelter.getDescription(), part1Markup(shelter)));
    }
``` 
- Бот может выдать расписание работы приюта и адрес, схему проезда.
``` java
// "Адрес, время работы".
public void shelterWorkingHours(Long id, Shelter shelter) {
        sendResponse(sendMessagePart1(id, shelter.getWorkingHours(), part1Markup(shelter)));
    }
```
- Бот может выдать контактные данные охраны для оформления пропуска на машину.
``` java
// "Пропуск в приют".
public void shelterPass(Long id, Shelter shelter) {
        sendResponse(sendMessagePart1(id, shelter.getSecurityContacts(), part1Markup(shelter)));
    }
```
- Бот может выдать общие рекомендации о технике безопасности на территории приюта.
``` java
// "Техника безопасности".
public void shelterSafety(Long id, Shelter shelter) {
        sendResponse(sendMessagePart1(id, shelter.getSafetyPrecautions(), part1Markup(shelter)));
    }
```
- Бот может принять и записать контактные данные для связи.
``` java
// "Ваши контакты для связи".
** Код в процессе реализации
```
- Если бот не может ответить на вопросы клиента, то можно позвать волонтера.
``` java
// "Волонтер". Ссылка на волонтера.
private InlineKeyboardMarkup part1Markup(Shelter shelter) {
        String shelterName = shelter.getName();
        return new InlineKeyboardMarkup(
                new InlineKeyboardButton("О приюте").callbackData(shelterName + "_info"),
                new InlineKeyboardButton("Адрес, время работы").callbackData(shelterName + "_hours")
        ).addRow(new InlineKeyboardButton("Пропуск в приют").callbackData(shelterName + "_pass"),
                        new InlineKeyboardButton("Техника безопасности").callbackData(shelterName + "_safety")
                ).addRow(new InlineKeyboardButton("Ваши контакты для связи").callbackData(shelterName + "_contacts"),
                        new InlineKeyboardButton("Волонтер").url("https://t.me/Anton_Ryabinin"))
                .addRow(new InlineKeyboardButton("Назад к выбору приюта").callbackData("back"));
    }
```

Большая часть методов из этого этапа выводит информацию из класса _**Constants**_, в котором находятся String обьекты с сообщениями для пользователя. 
``` java
// Пример
public class Constants {

    public static String DOG_SHELTER_DESCRIPTION = """
            Приют работает с 2019 года. В приоритете — спасение сбитых машинами и больных животных.\s
            За период своей деятельности волонтеры спасли более 80 собак, но удалось пристроить только четверых.
             Остальные ждут свой дом, где они будут считаться членами семьи.\s
            Все собаки в приюте имеют паспорта, привиты и кастрированы. В социальных сетях приют старается повышать
             осведомленность людей о важности вакцинации, стерилизации, гуманного отношения к животным.\s
            Приют старается повысить осведомленность людей о важности содержания собак в вольерах,
             так как на цепи собака становится дикой, раздражительной, недоверчивой,
             подавленной и агрессивной по отношению к хозяину.""";
...
```
<a name="new-user-consultation2"></a>
### 3. Консультация с потенциальным хозяином животного из приюта

*На данном этапе бот помогает потенциальным усыновителям животного из приюта разобраться с бюрократическими (оформление
договора) и бытовыми (как подготовиться к жизни с животным) вопросами.*

*Основная задача: дать максимально полную информацию о том, как предстоит подготовиться человеку ко встрече с новым
членом семьи.*

- Бот приветствует пользователя.
``` java
// Приветственное сообщение при нажатии кнопки "Как взять животное из приюта" из 1 этапа, которое сопровождается следующим набором кнопок из метода part2Markup (Shelter shelter)

public void part2(Long id, Shelter shelter) {
        sendResponse(sendMessagePart2(id, "Здравствуйте! Это 2-ой этап", part2Markup(shelter)));
    }



private InlineKeyboardMarkup part2Markup(Shelter shelter) {
        String shelterName = shelter.getName();
        InlineKeyboardMarkup part2Keyboard = null;
        if (shelter.getShelterType().equals(ShelterType.DOGS_SHELTER)) {
            part2Keyboard = new InlineKeyboardMarkup(
                    new InlineKeyboardButton("Знакомство с собакой")
                            .callbackData(shelterName + "_acquaintance"),
                    new InlineKeyboardButton("Документы от опекуна")
                            .callbackData(shelterName + "_documents")
            ).addRow(new InlineKeyboardButton("Транспортировка собаки")
                                    .callbackData(shelterName + "_transportation"),
                            new InlineKeyboardButton("Дом для щенка")
                                    .callbackData(shelterName + "_little")
                    ).addRow(new InlineKeyboardButton("Дом для взрослой собаки")
                                    .callbackData(shelterName + "_adult"),
                            new InlineKeyboardButton("Дом для собаки с ограничениями")
                                    .callbackData(shelterName + "_restricted")
                    ).addRow(new InlineKeyboardButton("Первое общение с собакой")
                                    .callbackData("first_meeting"),
                            new InlineKeyboardButton("ЦКФ города Астана")
                                    .url("https://zoosfera.kz/club#contact"))
                    .addRow(new InlineKeyboardButton("Причины отказа приюта отдать собаку")
                            .callbackData(shelterName + "_reasons_for_refusal"))
                    .addRow(new InlineKeyboardButton("Обратиться к волонтеру")
                            .url("https://t.me/Anton_Ryabinin"))
                    .addRow(new InlineKeyboardButton("Запишем ваши контактные данные")
                            .callbackData(shelterName + "_contacts"))
                    .addRow(new InlineKeyboardButton("Назад к выбору приюта")
                            .callbackData("back"));
        } else if (shelter.getShelterType().equals(ShelterType.CATS_SHELTER)) {
            part2Keyboard = new InlineKeyboardMarkup(
                    new InlineKeyboardButton("Знакомство с кошкой")
                            .callbackData(shelterName + "_acquaintance"),
                    new InlineKeyboardButton("Документы от опекуна")
                            .callbackData(shelterName + "_documents")
            ).addRow(new InlineKeyboardButton("Транспортировка кошки")
                                    .callbackData(shelterName + "_transportation"),
                            new InlineKeyboardButton("Дом для котёнка")
                                    .callbackData(shelterName + "_little")
                    ).addRow(new InlineKeyboardButton("Дом для взрослой кошки")
                                    .callbackData(shelterName + "_adult"),
                            new InlineKeyboardButton("Дом для кошки с ограничениями")
                                    .callbackData(shelterName + "_restricted"))
                    .addRow(new InlineKeyboardButton("Причины отказа приюта отдать кошку")
                            .callbackData(shelterName + "_reasons_for_refusal"))
                    .addRow(new InlineKeyboardButton("Обратиться к волонтеру")
                            .url("https://t.me/Anton_Ryabinin"))
                    .addRow(new InlineKeyboardButton("Запишем ваши контактные данные")
                            .callbackData(shelterName + "_contacts"))
                    .addRow(new InlineKeyboardButton("Назад к выбору приюта")
                            .callbackData("back"));
        }
        return part2Keyboard;
    }

```
- Бот может выдать правила знакомства с животным до того, как забрать его из приюта.
``` java
// При выборе "О приюте".
public void acquaintanceWithPet(Long id, Shelter shelter) {
        sendResponse(sendMessagePart2(id, shelter.getAcquaintance(), part2Markup(shelter)));
    }
```
- Бот может выдать список документов, необходимых для того, чтобы взять животное из приюта.
``` java
// "Документы от опекуна".
public void documentsForPetOwner(Long id, Shelter shelter) {
        sendResponse(sendMessagePart2(id, shelter.getContractDocuments(), part2Markup(shelter)));
    }
```
- Бот может выдать список рекомендаций по транспортировке животного.
``` java
// "Транспортировка собаки/кота".
public void transportation(Long id, Shelter shelter) {
        sendResponse(sendMessagePart2(id, shelter.getTransportation(), part2Markup(shelter)));
    }
```
- Бот может выдать список рекомендаций по обустройству дома для щенка/котенка.
``` java
// "Дом для щенка/котенка".
public void homeForLittlePet(Long id, Shelter shelter) {
        sendResponse(sendMessagePart2(id, shelter.getHomeForLittle(), part2Markup(shelter)));
    }
``` 
- Бот может выдать список рекомендаций по обустройству дома для взрослого животного.
``` java
// "Дом для взрослого щенка/котенка".
public void homeForAdultPet(Long id, Shelter shelter) {
        sendResponse(sendMessagePart2(id, shelter.getHomeForAdult(), part2Markup(shelter)));
    }
``` 
- Бот может выдать список рекомендаций по обустройству дома для животного с ограниченными возможностями (зрение,
  передвижение).
``` java
// "Дом для собаки/котов с ограничениями".
public void homeForRestrictedPet(Long id, Shelter shelter) {
        sendResponse(sendMessagePart2(id, shelter.getHomeForRestricted(), part2Markup(shelter)));
    }
```
- Бот может выдать советы кинолога по первичному общению с собакой *(неактуально для кошачьего приюта, реализовать
  только для приюта для собак).*
``` java
// " ".
Код в реализации
```
- Бот может выдать рекомендации по проверенным кинологам для дальнейшего обращения к ним *(неактуально для кошачьего
  приюта, реализовать только для приюта для собак).*
``` java
// " ".
Код в реализации
```
- Бот может выдать список причин, почему могут отказать и не дать забрать собаку из приюта.
``` java
// "Причины отказа приюта отдать собаку/кота".
public void reasonsForRefusal(Long id, Shelter shelter) {
        sendResponse(sendMessagePart2(id, REASONS_FOR_REFUSAL, part2Markup(shelter)));
    }
```
- Бот может принять и записать контактные данные для связи. *(Важно: база данных для пользователей разных приютов должна
  быть разной.)*
``` java
// " ".
Код в реализации
```
- Если бот не может ответить на вопросы клиента, то можно позвать волонтера.
``` java
// "Обратиться к волонтеру".
Код идентичен коду из второго этапа
```
Так же, как и во втором этапе, большая часть методов выводит информацию из класса _**Constants**_


<a name="keeping-a-pet"></a>
## Этап в разработке
```
### 4. Ведение питомца

*После того как новый усыновитель забрал животное из приюта, он обязан в течение месяца присылать информацию о том, как
животное чувствует себя на новом месте. В ежедневный отчет входит следующая информация:*

- *Фото животного.*
- *Рацион животного.*
- *Общее самочувствие и привыкание к новому месту.*
- *Изменение в поведении: отказ от старых привычек, приобретение новых.*

*Отчет нужно присылать каждый день, ограничений в сутках по времени сдачи отчета нет. Каждый день волонтеры отсматривают
все присланные отчеты после 21:00. В случае, если усыновитель недолжным образом заполнял отчет, волонтер через бота
может дать обратную связь в стандартной форме: «Дорогой усыновитель, мы заметили, что ты заполняешь отчет не так
подробно, как необходимо. Пожалуйста, подойди ответственнее к этому занятию. В противном случае волонтеры приюта будут
обязаны самолично проверять условия содержания животного».*

*В базу новых усыновителей пользователь попадает через волонтера, который его туда заносит. Для усыновителей кошачьего
приюта база одна, для собачьего приюта — другая.*

*Задача бота — принимать на вход информацию и в случае, если пользователь не присылает информации, напоминать об этом, а
если проходит более 2 дней, то отправлять запрос волонтеру на связь с усыновителем.*

*Как только период в 30 дней заканчивается, волонтеры принимают решение о том, остается животное у хозяина или нет.
Испытательный срок может быть пройден, может быть продлен на срок еще 14 или 30 дней, а может быть не пройден.*

- Бот может прислать форму ежедневного отчета.
- Если пользователь прислал только фото, то бот может запросить текст.
- Если пользователь прислал только текст, то бот может запросить фото.
- Бот может выдать предупреждение о том, что отчет заполняется плохо (делает волонтер):
  «*Дорогой усыновитель, мы заметили, что ты заполняешь отчет не так подробно, как необходимо. Пожалуйста, подойди
  ответственнее к этому занятию. В противном случае волонтеры приюта будут обязаны самолично проверять условия
  содержания животного».*
- Если усыновитель прошел испытательный срок, то бот поздравляет его стандартным сообщением.
- Если усыновителю было назначено дополнительное время испытательного срока, то бот сообщает ему и указывает количество
  дополнительных дней (14 или 30 дней).
- Если усыновитель не прошел испытательный срок, то бот уведомляет его об этом и дает инструкции по дальнейшим шагам.
- Если бот не может ответить на вопросы клиента, то можно позвать волонтера.
```
