1/What is JSX, and why is it used?
JSX (JavaScript XML) হলো React-এ একটি সিনট্যাক্স (syntax) যা JavaScript কোডের ভেতরে HTML এর মতো কোড লিখতে দেয়।
এটি দেখতে অনেকটা HTML এর মতো হলেও আসলে এটি JavaScript এর মধ্যে লেখা কোড।

JSX ব্যবহার করলে কোড ছোট এবং সহজবোধ্য হয়।

UI কেমন দেখাবে তা সরাসরি কোডে লেখা যায়।


2//What is the difference between State and Props?

State হলো একটি কম্পোনেন্টের ভেতরের ডাটা, যা সময়ের সাথে পরিবর্তিত হতে পারে।

Props হলো parent কম্পোনেন্ট থেকে child কম্পোনেন্টে পাঠানো ডাটা।

3//What is the useState hook, and how does it work?
ans:
useState হলো React এর একটি Hook যা ফাংশনাল কম্পোনেন্টে state তৈরি ও ম্যানেজ করতে ব্যবহার করা হয়।

useState একটি ভ্যারিয়েবল এবং সেটিকে আপডেট করার জন্য একটি ফাংশন দেয়।

প্রথমবার রেন্ডার করার সময় আমরা useState(initialValue) দিয়ে একটি প্রাথমিক মান দিই।


4// How can you share state between components in React?
ans:
React-এ একাধিক কম্পোনেন্টের মধ্যে state শেয়ার করার জন্য বিভিন্ন উপায় আছে:

Props ব্যবহার করে → parent থেকে child কম্পোনেন্টে state পাঠানো হয়।

Lifting State Up → যদি দুই sibling কম্পোনেন্টের মধ্যে state শেয়ার করতে হয়, তবে state parent এ রাখা হয় এবং props দিয়ে নিচে পাঠানো হয়।

Context API → অনেকগুলো কম্পোনেন্টে একই state ব্যবহার করার দরকার হলে Context API ব্যবহার করা হয়।

State Management Libraries → যেমন Redux, Zustand ইত্যাদি।


5///How is event handling done in React?
ans:
React-এ event handling অনেকটা HTML এর event handling এর মতো, তবে এখানে event handler গুলো camelCase ফরম্যাটে লেখা হয় এবং JSX এর ভেতরে ফাংশন হিসেবে ব্যবহার করা হয়।
