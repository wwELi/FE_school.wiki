1, for...in
   只能遍历得到所有的key（还会遍历手动添加的其他键，甚至包括原型链上的键），所以更偏向于遍历对象。
    ` let arr = [1,3];`
     `arr.a = 'hello';`
     `for(let i in arr){`
        `console.log(i) // 1 3 hello`
     `}`
2, forEach
   不能跳出循环，continue,break命令或return命令都不能奏效。

3 for...of
   遍历得到value
   let arr = [1,3,4];
   for(let [key, value] of arr.entries()){
      console.log(key,value); // 01 13 24
   }

