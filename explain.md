# Week 5 - JavaScript Fundamentals explain.md

ไฟล์นี้อธิบายการทำงานของโค้ด และแสดงผลลัพธ์ (Output) สำหรับแต่ละ Activity ตามที่กำหนด

## 2.1 01-variables.js

Challenge: Create a Person Object

const student = {
firstName: "Alice",
lastName: "Smith",
age: 20,
gpa: 3.8,
courses: ["HTML", "CSS", "JavaScript"],
isActive: true,
getFullName() {
return `${this.firstName} ${this.lastName}`;
},
getInfo() {
return `${this.getFullName()}, Age: ${this.age}, GPA: ${this.gpa}`;
}
};

## การทำงาน

- เก็บข้อมูลนักเรียนในรูป Object
- ใช้ this เพื่อเข้าถึงค่าภายใน object
- getFullName() รวมชื่อ–สกุล
- getInfo() แสดงข้อมูลทั้งหมด

Output
Full name: Alice Smith
Info: Alice Smith, Age: 20, GPA: 3.8
Courses: HTML, CSS, JavaScript

## 2.2 02-functions.js

8. Returning Objects
   function createUser(firstName,lastName,age){
   return {
   firstName,
   lastName,
   age,
   email:`${firstName.toLowerCase()}.${lastName.toLowerCase()}@example.com`,
   getFullName(){
   return `${this.firstName} ${this.lastName}`;
   }
   }
   }

การทำงาน

- ส่งกลับ object-ทำให้สร้าง user ได้หลายคน
- shorthand-firstName = firstName
- method ภายใน-object ใช้ this

Output
Email: john.doe@example.com
Full name: John Doe

9. Function as Parameter (Callback)
   function processArray(arr,callback){
   const result=[]
   for(const item of arr){
   result.push(callback(item))
   }
   return result
   }

การทำงาน

- callback(item)-ส่งค่าไปประมวลผล
- push-เก็บค่าใหม่

Output
Original: [1,2,3,4,5]
Doubled: [2,4,6,8,10]
Squared: [1,4,9,16,25]

## 2.3 03-control-flow.js

5. Short-Circuit Evaluation
   const userName = admin?.name || user.name || "Anonymous";

การทำงาน

- admin?.name-undefined
- user.name-"John"
- จบ-เพราะเจอค่า true แล้ว

Output
User name: John
User profile: undefined

7. Form Validation

ตรวจทุก field และเก็บ error ใน array

Output
Valid user: { isValid:true, errors:[] }
Invalid user: { isValid:false, errors:[...] }

## 2.4 04-loops.js

9. Method Chaining
   const evenStrings = data
   .filter(n=>n%2===0)
   .map(n=>`${n}²=${n*n}`)
   .join(", ");

การทำงาน

- filter-เลือกเลขคู่
- map-ยกกำลัง
- join-รวมเป็น string

Output
Even numbers squared: 2²=4, 4²=16, 6²=36, 8²=64, 10²=100
Average: 30

10. Challenge: Student Grades
    ใช้ map, filter, reduce, sort วิเคราะห์ข้อมูลนักเรียน
    Output
    Names: Alice, Bob, Charlie, Diana, Eve
    High scorers: Alice (95), Charlie (85), Diana (92), Eve (88)
    Class average: 87.00
    Top scorer: Alice (95)

## 2.5 05-integration.js

Quiz Application

ระบบสุ่มตอบคำถาม ตรวจคำตอบ และสรุปคะแนน

การทำงาน

- Math.random-สุ่มคำตอบ
- forEach-ทำทีละข้อ
- filter-นับข้อถูก
- reduce-สรุปสถิติ

ตัวอย่าง Output
FINAL SCORE: 3/5 (60.0%)
GRADE: D
Correct: 3
Incorrect: 2
