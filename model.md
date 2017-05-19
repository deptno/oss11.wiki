모델
===

## Subject

> 과목, 그룹등으로 구분되는 주제에 대한 모델로 문제 형식에 대한 타입을 지닌다.

```
Subject {
	id: string;
	name: string;
	description: string;
	supportedTypes: EQuestion[];
}
```

## User

> 사용자에 대한 타입으로 `생성자`, `소비자`, `MD` 등을 가진다.

```
User {
	id: string;
	name: string;
	email: string;
	mobile: string;
	phone: string;
	address: string;
	permissions: UserPermission[];
	...otherUserInfo;
	...billingInfo; 
}
```

## UserPermission

> 허가 정보에 대한 타입으로 `문제`에 대한 퍼미션 정보를 포함한다.

```
Permission {
	id: string;
	name: EUserPermission;
	problems: Question[];
	default?: boolean;	
}
```

## Question

> 문제에 대한 타입으로

```
Question {
	id: string;
	permissions: QuestionPermission[]; // 나중을 위해
	difficulty: EDifficulty;
	popularity: number;
	producer: string; // UserId
	...QuestionData;
}
```

## QuestionData

> 문제에 대한 정보

*문제안에 문제가 있을 경우 처리가 필요*

```
QuestionData {
	type: EQuestion;
	description: string; // 지문
	questions: string[];
	answers: any[];
	resource: string[]; // url
}
```

## Paper

```
Paper {
	id: string;
	name: string;
	problems: Question[];
	timeout: number; // timestamp;
	md: string; // UserId
}
```

## GradedPaper

> 할당된 시험지에 대한 데이터

```
GradedPaper {
	id: string;
	paperId: string; // paperId
	solved: ESolved;
	score: number;
	maxScore: number;
	hit: number;
	maxHit: number;
}
```