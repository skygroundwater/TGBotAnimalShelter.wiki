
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

### Смеха таблиц БД:

<img width="617" alt="Снимок экрана 2023-07-11 в 22 57 53" src="https://github.com/skygroundwater/TGBotAnimalShelter/assets/113853317/848971b3-96b1-44c3-a84f-6957cd75b65d">

<a name="project-description"></a>
## Описание проекта. 

Главная цель - создание телеграмм-бота, который сможет отвечать на популярные вопросы людей о том, что нужно знать и уметь, чтобы забрать животное из приюта.

Также волонтеры приюта в течение месяца просят новых хозяев присылать ежедневный отчет о том, как животное приспосабливается к новой обстановке. Эту часть работы заказчик тоже попросил передать боту.

<a name="functional"></a>
## Функционал.

_*Забегая вперед_

Все входящие через взаимодействие с кнопками запросы от пользователя прогоняются через метод _**callbackQueryCheck(CallbackQuery callbackQuery)**_ и _**callBackQueryConstantCheck(CallbackQuery callbackQuery, Shelter shelter)**_, которые производят реализацию метода по соответствующему запросу и выглядит так: 
``` java
 public Optional<Object> callbackQueryCheck(CallbackQuery callbackQuery) {

        String data = callbackQuery.data();
        Long chatId = callbackQuery.from().id();

        if ("cat_shelter".equals(data)) this.shelterMenu(chatId, catShelter);
        if ("dog_shelter".equals(data)) this.shelterMenu(chatId, dogShelter);

        if ("back".equals(data)) {
            choosePetMenu = 0;
            sender.sendStartMessage(chatId);
        }

        if ("_contacts".equals(data)) return Optional.ofNullable(contactBlock.sendMessageToTakeName(chatId));
        if ("_report".equals(data)) return Optional.ofNullable(reportRequestBlock.startReportFromPetOwner(chatId));
        if ("i_am_volunteer".equals(data)) return Optional.ofNullable(volunteerBlock.startWorkWithVolunteer(chatId));

        if ("_get_cat".equals(data)) {
            choosePetForPotentialOwnerBlock.sendNotShelteredAnimals(data, chatId);
            choosePetMenu(catShelter);
        }
        if ("_get_dog".equals(data)) {
            choosePetForPotentialOwnerBlock.sendNotShelteredAnimals(data, chatId);
            choosePetMenu(dogShelter);
        }
        if ("_animal_info".equals(data)) choosePetForPotentialOwnerBlock.getAnimalInfo(animal, chatId);
        if ("_animal_photo".equals(data)) choosePetForPotentialOwnerBlock.getPetPhotoFromShelter(animal, chatId);
        if ("_animal_approve".equals(data)) choosePetForPotentialOwnerBlock.getPetFromShelter(animal, chatId);

        if ("volunteer".equals(data)) {
            return Optional.ofNullable(chat.startChat(chatId, "Здравствуйте. С вами хочет поговорить усыновитель. " + callbackQuery.from().firstName()));
        }
        if ((dogShelterName + "_first_meeting").equals(data)) {
            return Optional.ofNullable(becomingPart.firstMeetingWithDog(callbackQuery.from().id(), dogShelter));
        }
        if (data.contains(dogShelterName)) {
            callBackQueryConstantCheck(callbackQuery, dogShelter);
        } else if (data.contains(catShelterName)) {
            callBackQueryConstantCheck(callbackQuery, catShelter);
        }
        return Optional.empty();
    }

======================================

public SendResponse callBackQueryConstantCheck(CallbackQuery callbackQuery, Shelter shelter) {
        String shelterName = shelter.getName();
        String data = callbackQuery.data();
        Long id = callbackQuery.from().id();
        if ((shelterName + "_shelter_info").equals(data)) return introductionPart.welcome(id, shelter);
        if ((shelterName + "_info").equals(data)) return introductionPart.shelterInfo(id, shelter);
        if ((shelterName + "_hours").equals(data)) return introductionPart.shelterWorkingHours(id, shelter);
        if ((shelterName + "_pass").equals(data)) return introductionPart.shelterPass(id, shelter);
        if ((shelterName + "_safety").equals(data)) return introductionPart.shelterSafety(id, shelter);
        if ((shelterName + "_shelter_consultation").equals(data)) return becomingPart.welcome(id, shelter);
        if ((shelterName + "_acquaintance").equals(data)) return becomingPart.acquaintanceWithPet(id, shelter);
        if ((shelterName + "_documents").equals(data)) return becomingPart.documentsForPetOwner(id, shelter);
        if ((shelterName + "_transportation").equals(data)) return becomingPart.transportation(id, shelter);
        if ((shelterName + "_little").equals(data)) return becomingPart.homeForLittlePet(id, shelter);
        if ((shelterName + "_adult").equals(data)) return becomingPart.homeForAdultPet(id, shelter);
        if ((shelterName + "_restricted").equals(data)) return becomingPart.homeForRestrictedPet(id, shelter);
        if ((shelterName + "_reasons_for_refusal").equals(data)) return becomingPart.reasonsForRefusal(id, shelter);
        else throw new CallBackQueryNotRecognizedException();
    }
```
<a name="query-Definition"></a>
### 1. Определение запроса по команде /start

*Это входная точка общения бота с пользователем.*

- Бот приветствует нового пользователя, рассказывает о себе и просит пользователя выбрать приют:

    ![image](https://github.com/skygroundwater/TGBotAnimalShelter/assets/113853317/8b512f75-d747-4c29-bbf8-87e9ea75b9c8)
 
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
                        /*
                           Производится проверка на наличие скрытых данных в обновлении от кнопок
                         */
                        if (update.callbackQuery() != null) {
                            /*
                          Если есть, то, используя отдельную сущность CallBackChecker осуществляем проверку этих данных
                             */
                            checker.callbackQueryCheck(update.callbackQuery());
                        } else {
                            /*
                            Если таких данных нет, то отправляемся проверять сообщение
                             */
                            Message message = update.message();
                            Long chatId = message.chat().id();
                            String text = message.text();
                            /*
                            Сначала проверяем текст сообщения на команды
                             */
                            if ("/start".equals(text)) {
                                contactBlock.savePotentialPetOwner(update);
                                sender.sendStartMessage(chatId);
                            }
                            /*
                            Если команды не поступало, то приступаем к
                            проверкам статуса пользователя на данном этапе
                             */

                            /*
                            Сначала проверяем на статус записи контактов пользователя
                             */
                            if (contactBlock.checkContactRequestStatus(chatId)) {
                                contactBlock.contactsRequestBlock(chatId, message);
                            }

                            /*
                            Далее проверяем на статус записи отчета о питомце
                             */
                            if (reportRequestBlock.checkReportRequestStatus(chatId)) {
                                reportRequestBlock.reportFromPetOwnerBlock(chatId, message);
                            }
                            /*
                            Далее проверяем, если это волонтёр, то сначала на то,
                            находится ли он в статусе проверяющего отчеты
                             */
                            if (volunteerBlock.checkOfficeStatusForVolunteer(chatId)) {
                                volunteerBlock.reportCheckingByVolunteerBlock(chatId, message);
                            }
                            /*
                            Далее проверяем на статус того, является ли пользователь
                            на данный момент в чате с волонтёром
                             */
                            if (chat.checkPetOwnerChatStatus(chatId)) {
                                chat.continueChat(chatId, null, text);
                            }
                            /*
                            Здесь мы проверяем является ли пользователь самим волонтером
                             */
                            if (chat.checkVolunteer(chatId)) {
                                chat.continueChat(null, chatId, text);
                            }

                            if (choosePetForOwnerBlock.checkNotShelteredAnimals()) {
                                checker.inputNameFromUser(chatId, text);
                            }
                        }
                    });
        } catch (Exception e) {
            logger.error(e.getMessage(), e);
        }
        return UpdatesListener.CONFIRMED_UPDATES_ALL;
    }
```
_где **contactBlock.savePotentialPetOwner(update)** и **sender.sendStartMessage(chatId)**:_
``` java
// Выводит приветсвенное сообщение и кнопки для выбора одного из приютов.
public SendResponse sendStartMessage(Long chatId) {
        SendMessage sendMessage = new SendMessage(chatId, START_MESSAGE);
        sendMessage.replyMarkup(new InlineKeyboardMarkup(
                new InlineKeyboardButton("Приют для собак ").callbackData("dog_shelter"),
                new InlineKeyboardButton("Приют для кошек ").callbackData("cat_shelter"))
                .addRow(new InlineKeyboardButton("Вы волонтёр").callbackData("i_am_volunteer")));
        return sendResponse(sendMessage);
    }

// Сохраняет пользователя в базу данных как потенциального опекуна для животного.
public PetOwner savePotentialPetOwner(Update update) {
        if (checkUserForVolunteerStatus(update)) {
            return petOwnersService.savePotentialPetOwner(update);
        }else return null;
    }
```
- Далее, при выборе одного из приютов, бот выдает меню на выбор, с каким запросом пришел пользователь:

    ![image](https://github.com/skygroundwater/TGBotAnimalShelter/assets/113853317/52eb095d-d6bc-4642-9c56-9cd758003f39)

_реализация:_
``` java
// Сама менюшка
public SendResponse shelterMenu(Long chatId, Shelter shelter) {
        SendMessage sendMessage = null;
        String shelterName = shelter.getName();
        ShelterType shelterType = shelter.getShelterType();
        if(shelterType != null) {
            if (shelter.getShelterType().equals(ShelterType.DOGS_SHELTER)) {
                sendMessage = new SendMessage(chatId, "Это приют для собак " + shelterName);
                sendMessage.replyMarkup(shelterMenuMarkup(shelter));
            } else if (shelter.getShelterType().equals(ShelterType.CATS_SHELTER)) {
                sendMessage = new SendMessage(chatId, "Это приют для кошек " + shelterName);
                sendMessage.replyMarkup(shelterMenuMarkup(shelter));
            }
            if (sendMessage != null) {
                return sender.sendResponse(sendMessage);
            }
        }
        throw new NotReturnedResponseException();
    }

// Кнопки
public InlineKeyboardMarkup shelterMenuMarkup(Shelter shelter) {
        String shelterName = shelter.getName();
        return new InlineKeyboardMarkup(
                new InlineKeyboardButton("Узнать информацию о приюте").callbackData(shelterName + "_shelter_info"))
                .addRow(new InlineKeyboardButton("Как взять животное из приюта").callbackData(shelterName + "_shelter_consultation"))
                .addRow(new InlineKeyboardButton("Прислать отчет о питомце").callbackData("_report"))
                .addRow(new InlineKeyboardButton("Обратиться к волонтеру").callbackData("volunteer"));
    }
```
Вызов волонтера соединяет пользователя со свободным на данный момент волонтером, общение происходит через бота.

![image](https://github.com/skygroundwater/TGBotAnimalShelter/assets/113853317/a44a9fb7-3456-44f8-97da-4c7dfbbd0dbc)

<a name="new-user-consultation"></a>
### 2. Консультация с новым пользователем

*На данном этапе бот давает вводную информацию о приюте: где он находится, как и когда работает, какие правила
пропуска на территорию приюта, правила нахождения внутри и общения с животным. Функционал приюта для кошек и для собак
идентичный, но информация внутри будет разной, так как приюты находятся в разном месте и у них разные ограничения и
правила нахождения с животными.*

- Бот приветствует пользователя.

![image](https://github.com/skygroundwater/TGBotAnimalShelter/assets/113853317/5aed8cc1-0b41-4f47-8246-53d92d3a86b0)

``` java
// Приветственное сообщение при нажатии кнопки "Узнать информацию о приюте", которое сопровождается следующим набором кнопок из метода introductionPartMarkup(Shelter shelter)
public SendResponse welcome(Long chatId, Shelter shelter) {
        return sender.sendResponse(introductionPartMessage(chatId, "Здравствуйте!", introductionPartMarkup(shelter)));
    }

private InlineKeyboardMarkup introductionPartMarkup(Shelter shelter) {
        if(shelter == null) throw new RuntimeException();
        String shelterName = shelter.getName();
        return new InlineKeyboardMarkup(
                new InlineKeyboardButton("О приюте").callbackData(shelterName + "_info"),
                new InlineKeyboardButton("Адрес, время работы").callbackData(shelterName + "_hours")
        ).addRow(new InlineKeyboardButton("Пропуск в приют").callbackData(shelterName + "_pass"),
                        new InlineKeyboardButton("Техника безопасности").callbackData(shelterName + "_safety")
                ).addRow(new InlineKeyboardButton("Ваши контакты для связи").callbackData("_contacts"),
                        new InlineKeyboardButton("Обратиться к волонтеру").callbackData("volunteer"))
                .addRow(new InlineKeyboardButton("Назад к выбору приюта").callbackData("back"));
    }

```
- Бот может рассказать о приюте.
- Бот может выдать расписание работы приюта и адрес, схему проезда.
- Бот может выдать контактные данные охраны для оформления пропуска на машину.
- Бот может выдать общие рекомендации о технике безопасности на территории приюта.
- Бот может принять и записать контактные данные для связи.
_Запись контакта выглядит следующим образом:_

![image](https://github.com/skygroundwater/TGBotAnimalShelter/assets/113853317/7826f2ff-407a-4d99-aeac-a05007a3e3f0)

- Если бот не может ответить на вопросы клиента, то можно позвать волонтера.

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

![image](https://github.com/skygroundwater/TGBotAnimalShelter/assets/113853317/2b36dd7a-ae77-486b-8b73-a1760133b7e1)

``` java
// Приветственное сообщение при нажатии кнопки "Как взять животное из приюта" из 1 этапа, которое сопровождается следующим набором кнопок из метода becomingPartMarkup(Shelter shelter)

public SendResponse welcome(Long chatId, Shelter shelter) {
        String shelterName = shelter.getName();
        if (shelterName.equals(dogShelterName)) {
            return sender.sendResponse(becomingPart(chatId, "Здравствуйте! Это приют " +
                    dogShelterName + ". Здесь вы можете ознакомиться с приютом", becomingPartMarkup(shelter)));
        } else if (shelterName.equals(catShelterName)) {
            return sender.sendResponse(becomingPart(chatId, "Здравствуйте! Это приют " +
                    catShelterName + ". Здесь вы можете ознакомиться с приютом", becomingPartMarkup(shelter)));
        } else throw new RuntimeException();
    }



private InlineKeyboardMarkup becomingPartMarkup(Shelter shelter) {
        String shelterName = shelter.getName();
        InlineKeyboardMarkup keyboard = null;
        if (shelter.getShelterType().equals(ShelterType.DOGS_SHELTER)) {
            keyboard = new InlineKeyboardMarkup(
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
                                    .callbackData(shelterName + "_first_meeting"),
                            new InlineKeyboardButton("ЦКФ города Астана")
                                    .url("https://zoosfera.kz/club#contact"))
                    .addRow(new InlineKeyboardButton("Причины отказа приюта отдать собаку")
                            .callbackData(shelterName + "_reasons_for_refusal"))
                    .addRow(new InlineKeyboardButton("Обратиться к волонтеру")
                            .callbackData("_volunteer"))
                    .addRow(new InlineKeyboardButton("Запишем ваши контактные данные")
                            .callbackData("_contacts"))
                    .addRow(new InlineKeyboardButton("Взять собаку из приюта")
                            .callbackData("_get_dog"))
                    .addRow(new InlineKeyboardButton("Назад к выбору приюта")
                            .callbackData("back"));
        } else if (shelter.getShelterType().equals(ShelterType.CATS_SHELTER)) {
            keyboard = new InlineKeyboardMarkup(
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
                            .callbackData("volunteer"))
                    .addRow(new InlineKeyboardButton("Запишем ваши контактные данные")
                            .callbackData("_contacts"))
                    .addRow(new InlineKeyboardButton("Взять кошку из приюта")
                            .callbackData("_get_cat"))
                    .addRow(new InlineKeyboardButton("Назад к выбору приюта")
                            .callbackData("back"));
        }
        return keyboard;
    }

```
- Бот может выдать правила знакомства с животным до того, как забрать его из приюта.
- Бот может выдать список документов, необходимых для того, чтобы взять животное из приюта.
- Бот может выдать список рекомендаций по транспортировке животного.
- Бот может выдать список рекомендаций по обустройству дома для щенка/котенка.
- Бот может выдать список рекомендаций по обустройству дома для взрослого животного.
- Бот может выдать список рекомендаций по обустройству дома для животного с ограниченными возможностями (зрение,
  передвижение).
- Бот может выдать советы кинолога по первичному общению с собакой *(неактуально для кошачьего приюта, реализовать
  только для приюта для собак).*
- Бот может выдать рекомендации по проверенным кинологам для дальнейшего обращения к ним *(неактуально для кошачьего
  приюта, реализовать только для приюта для собак).*
- Бот может выдать список причин, почему могут отказать и не дать забрать собаку из приюта.
- Бот может принять и записать контактные данные для связи. *(Важно: база данных для пользователей разных приютов должна
  быть разной.)*
- Если бот не может ответить на вопросы клиента, то можно позвать волонтера.

Так же, как и во втором этапе, большая часть методов выводит информацию из класса _**Constants**_


<a name="keeping-a-pet"></a>
## Этап в разработке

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

![image](https://github.com/skygroundwater/TGBotAnimalShelter/assets/113853317/7855adca-d944-4db8-a54e-562bbdc3a5ed)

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

Отправка боту отчета о питомцах выглядит следующим образом:

![image](https://github.com/skygroundwater/TGBotAnimalShelter/assets/113853317/7c32e018-76af-486e-8a2f-c7a5dbfeb1c7)

