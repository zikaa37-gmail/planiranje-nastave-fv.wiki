**Nastavna oblast**
```javascript 
getSubjects(): Subject[] {
    return [
      { id: 1, name: 'Rukomet' },
      { id: 2, name: 'Kosarka' },
      { id: 3, name: 'Odbojka' },
      { id: 4, name: 'Gimnastika' },
      { id: 5, name: 'Atletika' },
      { id: 6, name: 'Provera motorickih sposobnosti' },
    ].sort((a, b) => a.name.localeCompare(b.name));
  }
```

** Tip casa**
```javascript
  getAreaTypes(): CodeName[] { //SubjectType
    return [
      { id: 1, name: 'Obucavanje' },
      { id: 2, name: 'Uvezbavanje' },
      { id: 3, name: 'Sistematizacija' },
    ]
  }

  getUnitPhases(): CodeName[] { // UnitPhase
    return [
      { id: 1, name: 'Uvodna' },
      { id: 2, name: 'Pripremna' },
      { id: 3, name: 'Osnovna' },
      { id: 4, name: 'Zavrsna' },
    ];
  }
```

**Predmeti (ostali)**
```javascript
  getCases(): CodeName[] { // Case
    return [
      { id: 1, name: 'Matematika' },
      { id: 2, name: 'Srpski jezik' },
      { id: 3, name: 'Biologija' },
      { id: 4, name: 'Hemija' },
      { id: 5, name: 'Fizika' },
      { id: 6, name: 'Engleski jezik' },
      { id: 7, name: 'Muzicka kultura' },
      { id: 8, name: 'Likovna kultura' },
      { id: 9, name: 'Građansko vaspitanje' },
      { id: 10, name: 'Verska nastava' },
      { id: 11, name: 'Istorija' },
      { id: 12, name: 'Geografija' },
      { id: 13, name: 'Tehnicko obrazovanje' },
      { id: 14, name: 'Informatika i racunarstvo' },
    ].sort((a, b) => a.name.localeCompare(b.name));
  }
```

**Nastavna sredstva**
```javascript
  getTeachingAids(): CodeName[] { //TeachingAids
    return [
      { id: 1, name: 'Kosarkaske lopte' },
      { id: 2, name: 'Rukometne lopte' },
      { id: 3, name: 'Odbojksake lopte' },
      { id: 4, name: 'Fudbalske lopte' },
      { id: 5, name: 'Gugl platforma' },
      { id: 6, name: 'Gimnasticke sprave' },
      { id: 7, name: 'Odbojkaska mreza' },
      { id: 8, name: 'Prepone' },
      { id: 9, name: 'Palice za stafetu' },
      { id: 10, name: 'Ozvucenje' },
      { id: 11, name: 'Strunjace' },
      { id: 12, name: 'Metar' },
      { id: 13, name: 'Vaga sa visinometrom' },
      { id: 14, name: 'Svedski sanduk' },
      { id: 15, name: 'Razboj' },
      { id: 16, name: 'Karike' },
      { id: 17, name: 'Stoperica' },
      { id: 18, name: 'Markeri' },
      { id: 19, name: 'Palice' },
      { id: 20, name: 'Vijace' },
      { id: 21, name: 'Obruci' },
      // { id: 22, name: 'Baloni' },
      // { id: 23, name: 'Lastis' },
      // { id: 24, name: 'Markeri' },
      // { id: 25, name: 'Cunjevi' },
      // { id: 26, name: 'Kosevi' },
      // { id: 27, name: '' },
      // { id: 28, name: '' },
      // { id: 29, name: '' },
      // { id: 30, name: '' },
    ].sort((a, b) => a.name.localeCompare(b.name));
  }
```

**Metode rada**
```javascript
  getTeachingMethods(): CodeName[] { //TeachingMethod
    return [
      { id: 1, name: 'Verbalna metoda' },
      { id: 2, name: 'Demonstracija - analiticka metoda' },
      { id: 3, name: 'Demonstracija - sinteticka metoda' },
      { id: 4, name: 'Demonstracija - kombinovana metoda' },
    ];
  }
```

**Oblici rada**
```javascript
  getWorkForms(): CodeName[] { //WorkingForm
    return [
      { id: 1, name: 'Frontalni oblik rada' },
      { id: 2, name: 'Grupni oblik rada' },
      { id: 3, name: 'Rad u paru' },
      { id: 4, name: 'Individualni rad' },
    ]
  }
```

**Tipovi ishoda**
```javascript
  getOutcomeTypes(): CodeName[] { //OutcomeType
    return [
      { id: 1, name: 'Fizicke sposobnosti' },
      { id: 2, name: 'Motoricke vestine' },
      { id: 3, name: 'Zdravstveno vaspitanje' },
    ].sort((a, b) => a.name.localeCompare(b.name));
  }
```
