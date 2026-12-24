# TODO:
- [ ] Figure out how modern websites work (ik raw html and thats it)
- [ ] Make a js function that converts text to and from pong with different encoding options
- [ ] Make a frontend
- [ ] Do it all on a static page for github (worst case scenario, I give it a domain)

# Pong Codes
A "pong code" is an encoded letter.  For example, the "pong code" of the letter "a" in the original format is "pong".  
I'm just referring to them as pong codes to make it easier to tell whether I'm saying the word or talking about an encoded character.  

# Codecs
Codecs are what this project uses to convert to and from pong format.  Currently, they're just json files that map a character to a pong code.  
I'm working on fleshing out some json schemas for them to make them easier to build upon.

# Capitalization
Due to the limited size of most pong codes, capitalized characters can be hard to preserve.  
Longpong can handle storing capitalized letters, but neither of the other current formats can.  
Rather than mapping the upper and lowercase characters separately, I'm going to add operations that will be used to convert a lowercase pong code to an uppercase pong code.
To tell if the pong code should be decoded as an uppercase character, I'll also add a few predicates.

# Operations
See [the schema](https://raw.githubusercontent.com/TurboJax/pong/refs/heads/main/schemas/operation.json) for more info.
These are the proposed operations:
- `insert_text`: Inserts some text into a specific point of the pong code.  
  Parameters:
  - `position`: The index to insert the text into
  - `text`: The text to insert
- `prepend_text`: Prepends the pong code with some text.  
  Parameters:
  - `text`: The text to insert
- `append_text`: Appends some text to the pong code.  
  Parameters:
  - `text`: The text to insert
- `capitalize_letter`: Capitalizes a letter of the pong code.  Fails if the letter cannot be capitalized or if the position is too large.
  Parameters:
  - `position`: The index of the character to capitalize
- `lowercase_letter`: Lowercases a letter of the pong code.  Fails if the letter cannot be lowercased or if the position is too large.
  Parameters:
  - `position`: The index of the character to lowercase

# Predicates
These are the proposed predicates:
- `all_of`: Matches the pong code if all of the child predicates match
  Parameters:
  `children`: An array of predicates
- `any_of`: Matches the pong code if any of the child predicates match
  Parameters:
  `children`: An array of predicates
- `not`: Matches the pong code if the child predicate doesn't match
  Parameters:
  `child`: The predicate to check and invert
- `is_capitalized`: Matches the pong code if the character at the specified position is capitalized
  Parameters:
  `position`: The index of the character to check
- `text_matches`: Matches the pong code if the text parameter appears at the specified position
  Parameters:
  `position`: The index to look for the text at
  `text`: The text to check for

# Extra Notes
Leftover pong codes from jax's format:
- P0Ng
- P0NG
- Pᴏng
- PᴏnG
- PᴏNg
- PᴏNG