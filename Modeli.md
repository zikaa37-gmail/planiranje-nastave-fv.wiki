# Korisnici - User management

**Korisnisnik**
```javascript
export interface User {
  id?: string | number;
  firstName: string;
  lastName: string;
  idNumber: string;
  email: string;
  phone: string;
  association?: string;
  imageUrl?: string;
  addresses?: Address[];
  schools?: string[] | number[];
  active?: boolean;
}
```

**Adresa korisnika ili skole**
```javascript
export interface Address {
  street: string;
  streetNumber: string;
  city: string;
  zipCode: string;
  active?: boolean;
}
```

**Skola**
```javascript
export interface School {
  id: string | number;
  name: string;
  address: Address;
  email?: string;
  phone?: string;
  schoolType: SchoolType;
  active?: boolean;
}
```

**Vrsta skole**
```javascript
export interface SchoolType {
  id: string | number;
  type: string;
}
```

**Strukovno udruzenje iz kojeg korisnik dolazi**
```javascript
export interface Association {
  id: string | number;
  name: string;
}
```


# Planovi - Docs management

**Adresa korisnika ili skole**
```javascript
export interface Doc { // Unit
  id: string | number;
  userId: string | number;
  orderNumber: number;
  subject: Subject;
  theme: string;
  expectations: string;
  exercisesList: SectionExercise[];
  creationDate: Date;
}
```

**Oblast koja se planira**
```javascript
export interface Subject {
  id: string | number;
  name: string;
}
```


**Faza casa**
```javascript
export interface Address {
  street: string;
  streetNumber: string;
  city: string;
  zipCode: string;
  active?: boolean;
}
```

**Veza faze casa i vezbi**
```javascript
export interface SectionExercise {
  section: Section;
  exercises: Exercise[];
}
```


# Vezbe - Exercises management

**Vezba**
```javascript
export interface Exercise {
  id?: string | number;
  name: string;
  description: string;
  subjectId: number;
  sectionId: number;
  images?: File[];
  status: string; // inactive, pending, active
}
```



# Ostalo - Shared models

**Fotografija korisnika ili vezbe**
```javascript
export interface Image {
  id?: string;
  imageUrl: string;
  blob: Blob;
}
```

# TO DO

**Mesecni operativni plan**
```javascript
export interface MonthlyOperationalPlan {
  id: string | number;
  grade: string;
  subject: Subject;
  ordinalNumber: number;
  units: Unit[];
  methods: string[];
  teachingAids: string[];
  evaluation?: string;
  literature?: string[];
  interdisciplinaryConnection: InterdisciplinaryConnection[];
  comment: string;
}
```

**Plan pojedinacnog casa**
```javascript
export interface Unit {
  id: string | number;
  name: string;
  outcomes: Outcome[];
  week?: string;
  ordinalNumber: number;
  subject: Subject;
  subjectType: string;
  active: boolean;
}
```

**Korelacije sa drugim predmetima**
```javascript
export interface InterdisciplinaryConnection {
  id: string | number;
  caseConnection: CaseConnection[];
}
```

**Pojedinacne veze unutar predmeta**
```javascript
export interface CaseConnection {
  case: Case;
  items: string[];
}
```

**Ishodi**
```javascript
export interface Outcome extends CodeName {
  outcomeType: OutcomeType;
  items: string[]
}
```

**Univerzalni interfejs**
```javascript
export interface CodeName {
  id: string | number;
  name: string;
}
```
