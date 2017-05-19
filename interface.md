인터페이스
===

```
type Score = number;
```

```
interface Question {
	getDescription(): string;
	getType(): string;

	playMedia(): void;
	answer(...answers): Score;
}

interface Paper {
	getQuestions(): Question[];
	pdf(): Promise<string>;
	grade(name): Score;
}

interface SolvedPaper {

}
```
