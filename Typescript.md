## 索引签名

```ts
interface StringArray {
  [index:string]:string
  length:number
}
```

同时包含`string`和`number`类型索引时，number对于值类型必须是string值类型的子类型。