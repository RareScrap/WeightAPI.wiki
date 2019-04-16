Добро пожаловать на страницу документации Minecraft WeightAPI!

WeightAPI позволяет вам интегрировать свою собственную систему расчета веса, легко добавлять поддержку веса в ваши кастомные инвентари и самим определять как вес будет влиять на геймплей.

## Я создал свой инвентарь. Как мне добавить поддержку веса?
Вам стоит лишь выбрасывать WeightChangedEvent, когда с вашим инвентарем происходит изменение, влияющее на его текущий вес. Чаще всего это либо добавление/удаления стака из инвентаря.

## Быстрый старт
Чтобы добавить в ваш мод поддержку инвентарей со вкладками, вам нужно сделать несколько простых вещей:
1. Наследуйте Container вашего инвентаря от класса [TabContainer](https://github.com/RareScrap/MinecraftTabInventory/blob/master/src/api/java/ru/rarescrap/tabinventory/TabContainer.java).
2. Наследуйте GuiContainer вашего инвентаря от [TabGuiContainer](https://github.com/RareScrap/MinecraftTabInventory/blob/master/src/api/java/ru/rarescrap/tabinventory/TabGuiContainer.java).
3. В время init фазы загрузки вашего мода вызовите [NetworkUtils#registerMessages()](https://github.com/RareScrap/MinecraftTabInventory/blob/c150f7446f4abd96af4dad09cc3ceb821d7cf763/src/api/java/ru/rarescrap/tabinventory/network/NetworkUtils.java#L23)
4. Во время инициализации объекта-контейнера на стороне клиента, добавьте ваш TabInventory к движку синхронизации, вызвав `getSync().addSync(tabInventory)`. [Пример](https://github.com/RareScrap/MinecraftTabInventory/blob/c150f7446f4abd96af4dad09cc3ceb821d7cf763/src/main/java/ru/rarescrap/example/gui/BagContainer.java#L39)

## НЕ быстрый старт
Если по какой-либо причине вы не можете наследоваться от TabContainer и TabGuiContainer, то вы можете самостоятельно имплементить интерфейсы из класса [SupportTabs](https://github.com/RareScrap/MinecraftTabInventory/blob/master/src/api/java/ru/rarescrap/tabinventory/SupportTabs.java):

### TabInventory и Contaner
Реализуйте в вашем контейнере интерфейс SupportTabs.Container:
 * Метод SupportTabs.Container#getTabInventory(String) - необходим чтобы получать инвентарь по его имени. Это полезно если ваш контейнер работает с несколькими TabInventory
 * SupportTabs.Container#getTabInventories() - должен возвращать Map с объектами в формате "ИМЯ_ИНВЕНТАРЯ->TAB_INVENTORY". Имейте ввиду что ключ и имя инвентаря из значения должны совпадать.
 * SupportTabs.Container#getSync() - возвращает объект синхронизации вашего контейнера. Рекомендую вам создать приватное поле типа TabInventorySync и возвращать его. Обратите так же внимание что в конструктор TabInventorySync необходимо передавать контейнер который наследуется от Container (прямо или косвенно) и реализует SupportTabs.Container!

### TabInventory и GuiContainer
Реализуйте в вашем гуи-контейнере интерфейс SupportTabs.Gui:
 * SupportTabs.Gui#getSynс() - должен возвращать объект синхронизации для контейнера который связан с вашим GuiContainer'ом. Вероятнее всего, вам достаточно будет такой реализации:
``` java
@Override
public TabInventorySync getSync() {
    return ((SupportTabs.Container) this.inventorySlots).getSync();
    // GuiContainer#inventorySlots - связанный контейнер
}
```