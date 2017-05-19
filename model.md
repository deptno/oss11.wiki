모델
===

## Subject

> 과목, 그룹등으로 구분되는 주제에 대한 모델로 문제 형식에 대한 타입을 지닌다.

```
Subject {
	id: string;
	name: string;
	description: string;
	supportedTypes: EProblem[];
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
	permissionInfos: UserPermission[];
	...otherUserInfo;
	...billingInfo; 
```

## UserPermission

> 허가 정보에 대한 타입으로 `문제`에 대한 퍼미션 정보를 포함한다.

```
Permission {
	name: EUserPermission[];
	problems: Problem[];
	default?: boolean;	
}
```

## Problem

> 문제에 대한 타입으로

```
Problem {
	id: string;
	permissions: ProblemPermission[]; // 나중을 위해
	data: IProblemData;
	difficulty: EDifficulty;
	popularity: number;
	owner: string; // UserId
}
```

## ProblemData

> 문제에 대한 정보

```
ProblemData {
	type: EProblem;
	question: string;
	answer: string;
}
```

## ExamPaper

```
ExamPaper {
	id: string;
	name: string;
	problems: Problem[];
	timeout: number; // timestamp;
	owner: string; // UserId
	solve: ExamPaperSolve;
}
```

## ExamPaperSolve

```
ExamPaperSolve {
	solved: ESolved;
	score: number;
	maxScore: number;
	hit: number;
	maxHit: number;
}
```