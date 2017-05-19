인터페이스
===

```
interface IModel {

}

interface IUser {
	getId(): string;
	getName(): string;
	getEmail(): string;
	getMobile(): string;
	getPhone(): string;
	getAddress(): string;
	permissionInfos: UserPermission[];
	...otherUserInfo;
	...billingInfo; 
}
```