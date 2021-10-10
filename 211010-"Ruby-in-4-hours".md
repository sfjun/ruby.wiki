youtube freeCodeCamp: "Ruby in 4 hours"

.print & puts
----
print "hello World"
puts "hello world"
----
+
hello Worldhello world

----
puts "hello world"
print "hello World"
----
+
hello world
hello World

.variables 
----
character_name = "John"
character_age = "35"

puts ("There once was a man named " + character_name)
puts ("he was " + character_age.to_s + " years old.")
character_name = "Tom"
puts ("He really liked th name " + character_name)
puts ("but didn't like being " + character_age.to_s +".")

----

.variable2
----
phrase = "Giraffe Academy"
puts phrase
puts phrase.upcase()
puts phrase.downcase()
puts phrase.length()
puts phrase.include? "Academy"
puts phrase.downcase.include? "academy"

puts phrase[8]
puts phrase[0,3]
puts phrase.index("a")

phrase = "  Giraffe Academy   "
puts phrase.strip()

----

.math & numbers

----
num = 20
puts ("my fav num " + num.to_s)

num = -20
puts num.abs()

num = 20.9
puts num.round()
puts num.ceil()
puts num.floor()

puts Math.sqrt(36)
puts Math.log(1)


num = 22.2
puts 1 + 7
puts 1.0 + 7
puts 10/7.0
----
 
.getting User input

plaformio-ide-terminal, install 
----

puts "Enter Your Name: "
name = gets.chomp() // 줄바뀜방지

puts "Enter Your Age: "
age = gets.chomp()

puts ("Hello " + name +", You are " + age)

----
chomp() 전
Mike
Hello Mike
, You are cool 

chomp() 이후
Enter Your Name:
Mike
Enter Your Age:
30

Hello Mike, You are 30

.Buiding a Calculator
----

puts "Enter a number: "
num1 = gets.chomp().to_f
puts "Enter another number: "
num2 = gets.chomp().to_f

puts (num1 + num2)

----

.Building s Mad Libs Game
----

puts "Enter a color: "
color = gets.chomp()

puts "Enter a Plural noun: "
plural_noun = gets.chomp()

puts "Enter a celebrity: "
celebrity = gets.chomp()

puts ("Roses are " + color)
puts (plural_noun + " are blue")
puts ("I love " + celebrity)

----

.Arrays
----
friends = Array["kevin","Karen","Oscar"]
friends[0] = "Dwight"
friends[5] = "holly"
puts friends[0]
puts friends[0,3]
puts friends

puts friends.length()
puts friends.include? "Karen"
puts friends.reverse()
puts friends.sort()

----

.Hashes
----

states = {
  "Pennsylvania" => "PA",
  "New York" => "NY",
  "Oregon" => "OR"
}

puts states["Pennsylvania"]

----

.Methods
----

def sayhi(name="no name", age= -1)
  puts ("Hello " + name + ", you are " + age.to_s)
end

sayhi("Mike", 73)

----

.Return Statement
----

def cube(num)
  return num * num * num, 70
  puts "hello"
end

puts cube(3)[1]

----

,If Statements
----

ismale = false
istall = false

if ismale and istall
  puts "You are a tall male"
elsif ismale and !istall
  puts "You are a short male"
elsif !ismale and istall
  puts "You are not male but are tall"
else
  puts "You either not male or not tall"
end
----

.If Statements(con't)
----

def max(num1, num2, num3)
  if num1 >= num2 and num1 >= num3
    return num1
  elsif num2 >= num1 and num2 >= num3
    return num2
  else
    return num3
  end
end

puts max(100,20,3)

----

.Buiding a Better Calculator
----
puts "Enter first number: "
num1 = gets.chomp().to_f
puts "Enter operator: "
op = gets.chomp()
puts "Enter second number: "
num2 = gets.chomp().to_f

if op == "+"
  puts (num1 + num2)
elsif op == "-"
  puts (num1 - num2)
elsif op =="/"
  puts (num1 / num2)
elsif op =="*"
  puts (num1 * num2)
else
  puts "Invalid operator"
end

----

.Case Expressions
----

def get_day_name(day)
  day_name = ""
  case day
  when "mon"
    day_name = "Monday"
  when "tue"
    day_name = "Tuesday"
  when "wed"
    day_name = "Wednsday"
  when "thu"
    day_name = "Thursday"
  when "fri"
    day_name = "Friday"
  when "sat"
    day_name = "Saturday"
  when "sun"
    day_name = "Sunday"
  else
    day_name = "Invalid abbreviation"
  end
  return day_name
end

puts get_day_name("dog")

----

.While Loopss
----

index = 1
while index <= 8
  puts index
  index = index + 1
end

----

.Building a Guessing Game
----

secret_word = "giraffe"
guess = ""
guess_count = 0
guess_limit = 3
out_of_guesses = false

while guess != secret_word and !out_of_guesses
  if guess_count < guess_limit
    puts "Enter guess: "
    guess = gets.chomp()
    guess_count += 1
  else
    out_of_guesses = true
  end
end

if out_of_guesses
  puts "You lose"
else
  puts "You Won!"
end

----

.For Loops
----
friends = ["Kevin", "Karen", "Oscar", "Angela", "Andy"]

6.times do |index|
  puts friends[index]
end

----
friends = ["Kevin", "Karen", "Oscar", "Angela", "Andy"]

for element in friends
  puts element
end

friends.each do | friend|
  puts friend
end

.Exponent Method
----

def pow(base_num, pow_num)
  result = 1
  pow_num.times do |index|
    result = result * base_num
  end
  return result
end

puts pow(5,2)

----

.Comments
----
#sfsfsfsfsfsf
=begin
sfsfsfsfsfsfsf
sfsfsfsfsfsf
=end
puts "Comments are fun"

----

.Reading Files
----

File.open("emp.txt", "r") do |file|
# file = File.open("emp.txt", "r")

  for line in file.readlines()
    puts line
  end

#  puts file.read()

#  puts file.readline()
#  puts file.readline()

#  puts file.readchar()
#  puts file.readchar()
#  puts file.readchar()

end

----

.Writing Files
----

File.open("emp.txt", "r+") do |file|
  file.readchar()
  file.write("Hi")
end

----

"a"는 추가, "w" 새로운파일쓰기?

File.open("emp.txt", "a") do |file|
  file.write("\nOscar1,  Accounting")
end

----
lucky_nums = [4,8,15,23,64]

begin
  # num = 10/0lu
  lucky_nums["dog"]
rescue ZeroDivisionError
  puts "Division by zero error"
rescue TypeError => e
  puts e
end
----

.Classes & Objects
----
class Book
  attr_accessor :title, :author, :pages
end

book1 = Book.new()
book1.title = "Harry Potter"
book1.author = "JK Rowling"
book1.pages = 400

book2 = Book.new()
book2.title = "Lord of the kings"
book2.author = "Tolken"
book2.pages = 500

puts book1.author
puts book2.author
----

.Initialize Method
----

class Book
  attr_accessor :title, :author, :pages
  def initialize(title, author, pages)
    @title = title
    @author = author
    @pages = pages
  end
end

book1 = Book.new("Harry Porter", "JK Rowling", 400)
book2 = Book.new("Lord of the kings","Tolken",500)

puts book1.author
# puts book2.author

----

.Object Mehods
----

class Student
  attr_accessor :name, :major, :gpa
  def initialize(name, major, gpa)
    @name = name
    @major = major
    @gpa = gpa
  end

  def has_honors
    if @gpa >= 3.5
      return true
    end
    return false
  end
end

student1 = Student.new("Jim", "Business", 2.6)
student2 = Student.new("Pam","Art", 3.6)

puts student2.has_honors

----

.Building a Quiz
----
class Question
   attr_accessor :prompt, :answer
   def initialize(prompt, answer)
     @prompt = prompt
     @answer = answer
   end
end

p1 = "What color are apples?\n(a)red\n(b)purple\n(c)orange"
p2 = "What color are bananas?\n(a)pink\n(b)red\n(c)yellow"
p3 = "What color are pears?\n(a)yellow\n(b)green\n(c)orange"

questions = [
  Question.new(p1, "a"),
  Question.new(p2, "c"),
  Question.new(p3, "b")
]

def run_test(questions)
  answer = ""
  score = 0
  for question in questions
    puts question.prompt
    answer = gets.chomp()
    if answer == question.answer
      score += 1
    end
  end
  puts ("You got " + score.to_s + "/" + questions.length().to_s)
end

run_test(questions)

----

.Inheritance
----
class Chef
  def make_chicken
    puts "The chef makes chicken"
  end
  def make_salad
    puts "The chef makes salad"
  end
  def make_special_dish
    puts "The chef makes special dish"
  end
end

class ItalianChef < Chef
  def make_special_dish
    puts "The chef makes eggplant parm"
  end
  def make_pasta
    puts "The chef makes pasta"
  end
end

chef = Chef.new()
chef.make_special_dish

italianchef = ItalianChef.new()
italianchef.make_pasta

----

.Modules
----
#test2.rb
module Tools
  def sayhi(name)
    puts "hello #{name}"
  end
  def saybye(name)
    puts "bye #{name}"
  end
end
----
+
----
#test3.rb
require_relative "test2.rb"
include Tools
Tools.saybye("sfjun")

----
.Inteactive Ruby(irb)
----
irb -v
irb
----