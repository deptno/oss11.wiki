Enum Type
===

## EProblem

> 문제에 대한 타입

```
type EProblem =
	'selection' |
	'short' |
	'essey' |
;
```

## EUser

> 유저에 대한 타입

```
type EUser =
	'producer' |
	'md' |
	'consumer'
;
```

## EUserPermission

> 유저에 대한 허가 타입

```
type EUserPermission =
	...
;
```

## EProblemPermission

> 문제에 대한 허가 타입

```
type EProblemPermission
	...
;
```

## ESolve

> 문제를 풀고 있는 중인가에 대한 타입

```
type ESolve =
	'dont' |
	'solving' |
	'solved'
;
```