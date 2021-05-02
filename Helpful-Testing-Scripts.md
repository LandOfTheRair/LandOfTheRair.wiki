
# Quickly roll one of each class

```
['Healer', 'Thief', 'Warrior', 'Mage'].forEach((char, idx) => {
  __rawSendSocketData('Selector:Emit:CharacterCreate', {
    slot: idx,
    name: char,
    gender: 'male',
    allegiance: 'Townsfolk',
    baseclass: char,
    weapons: 'Axes'
  });
});
```