1.                                                                                 Answer to the question number 1 :


প্রধান পার্থক্যগুলো:
a.Extension / Inheritance : 

interface সহজে extend করা যায়, অর্থাৎ নতুন প্রপার্টি যোগ করে বাড়ানো যায়।

type দিয়েও extend করা যায়, কিন্তু & (intersection) ব্যবহার করতে হয়।


b.Declaration Merging :

interface-এ একই নামে বারবার ঘোষণা করলে auto merge হয়।

type-এ merge হয় না, এক নাম দুইবার দিলে error

 c. Usage

interface সাধারণত object shape define করতে বেশি ব্যবহৃত হয়।

type object ছাড়াও union, tuple, primitives ইত্যাদি define করতে পারে।


5.                                                                               Answer to the question no : 5 :

a .Union Type :

একাধিক টাইপের যেকোনো একটি হতে পারে,  like :



type Id =   string | number;

let userId: ID;

userId = 101;        // valid
userId = "A102";    //   valid
// userId = true;   // not valid allowed



b.ntersection Type :

একাধিক টাইপকে একসাথে মিশিয়ে একটি নতুন টাইপ তৈরি করা হয় ,like :


type Person = {
  name: string;
};

type Employee =
{
  employeeId: number;
};

type Staff = Person & Employee;

const worker: Staff =
{
  name: "Rahim",
  employeeId: 123,
};




