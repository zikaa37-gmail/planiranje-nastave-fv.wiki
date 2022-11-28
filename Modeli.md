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

**Korelacije sa drugim predmetima**
export interface InterdisciplinaryConnection {
  id: string | number;
  caseConnection: CaseConnection[];
}

**Pojedinacne veze unutar predmeta**
export interface CaseConnection {
  case: Case;
  items: string[];
}

**Ishodi**
export interface Outcome extends CodeName {
  outcomeType: OutcomeType;
  items: string[]
}

**Univerzalni interfejs**
export interface CodeName {
  id: string | number;
  name: string;
}

