marks = []

for i in range(5):
    mark = int(input(f"Enter marks of student {i+1}: "))
    marks.append(mark)

highest = max(marks)
lowest = min(marks)
average = sum(marks) / len(marks)

count = 0
for mark in marks:
    if mark >= 50:
        count += 1

print("Highest Marks:", highest)
print("Lowest Marks:", lowest)
print("Average Marks:", average)
print("Students scoring 50 or more:", count)

if average >= 50:
    print("Class Passed")
else:
    print("Class Failed")
