# -CIS567-integrated-lab-2

user_input = input()

# Split into the character and the rest of the phrase
char = user_input[0]
phrase = user_input[2:]

count = phrase.count(char)

if count == 1:
    print(f'{count} {char}')
else:
    print(f"{count} {char}'s")
