Together with JointJS you can listen to eventing very easily!\
Here is an example of listening to an event with JointJS:
```ts
import events from "@joint-js/modules/events"

// spigot event -> https://helpch.at/docs/1.16.5/org/bukkit/event/block/BlockDropItemEvent.html
events.listen("BlockDropItemEvent", event => {
  let items = event.getItems();

  items.forEach(item => {
    console.log(item);
    item.getItemStack().setAmount(4);
  });
}, "uniqueEventListenerID"); // id is needed so that you can remove the event listening via **events.remove**

events.remove("BlockDropItemEvent", "uniqueEventListenerID");
```