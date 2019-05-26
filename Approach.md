# Approach

## 1. Solution.

After reading Problem statements multiple time understood the logic involved for finding words by doing mapping of number to words. Let's take 6686787825  and start mapping it with characters as follows

1. map 6 with configured Alphabets
<pre>
m
n
o
</pre>
2. map second digit -6 configured alphabets and append these with all prevision alphabets, I have following output.
<pre>
mm 
mn
mo 
nm
nn
no
om
on
oo
</pre>
3. map third digit -9 configured alphabets and append these with all prevision alphabets, I have following output.
<pre>
mmt
mnt
mot
nmt
nnt
*not*
omt
ont
oot

mmu 
mnu
mou
nmu
nnu
nou
omu
onu
oou

mmv 
mnv
mov
nmv
nnv
nov
omv
onv
oov
</pre>
4. Now have 3 characters are available and as per problem statement, smallest word can be of three characters.
Its time to search word in the dictionary and if word found, then mark this set of characters as word and continue with the same approach.
If the word does not present in the dictionary, then also continue with the same approach again for finding word having length than 3 characters.

## 2. Approach for Solution Implementation.
*Break down the solution in 3 parts*1. Configuration of digits to alphabets mapping
<pre>
1. Configuration of digits to alphabets mapping
2. Search word in Dictionary
3. Map number to word combinations
3. 1. Map number to set of characters
3. 2. Check this set of character is a word
3. 2. 1. If yes, then mark it as word and continue the same process with remaining digits
3. 2. 1. 1. continue the same process with remaining digits and searched set of charactors as a word - e.g. motor word
3. 2. 1. 2. continue the same process with remaining digits and without considering searched set of charactors as a word - e.g. motortruck word
3. 2. 2. If no, continue the same process with remaining digits
4. Manage validations
</pre>
## 3. Implementation
As I am going to write code in Ruby, I have implemented code in the following sequence. Now breaking steps in commits.

**Commit 1** - [6f5142546fb2e81a13151bd6a28ec8402acbdf68](https://github.com/DipakGhodekar/number_mapper/commit/6f5142546fb2e81a13151bd6a28ec8402acbdf68) - Application skeleton - First Commit
Committed skeleton for a solution with RSpec gem for testing purpose.

**Commit 2** - [c8052a70db66256768567d8aaef2ca79a684e2ca](https://github.com/DipakGhodekar/number_mapper/commit/c8052a70db66256768567d8aaef2ca79a684e2ca) - Configure digit with alphabets
Configure digit with Alphabets

**Commit 3** - [c1e5714f0703d7ac73cafbb53cd183aff5e8504d](https://github.com/DipakGhodekar/number_mapper/commit/c1e5714f0703d7ac73cafbb53cd183aff5e8504d) - Search word in Dictionary
Read Dictionary and search word in the dictonary

**Commit 4** - [b70557834b393405f1e8069484efe9caf730b7f7](https://github.com/DipakGhodekar/number_mapper/commit/b70557834b393405f1e8069484efe9caf730b7f7) - Map number to word combinations
1. Map number to set of characters
2. Check this set of character is a word
2. 1. If yes, then mark it as word
2. 1. 1. continue the same process with remaining digits and set of characters as a word
2. 1. 2. continue the same process with remaining digits and without considering searched set of characters as a word
2. 2. If no, continue the same process with remaining digits

**Commit 5** -  [99c3a281156714d10ef6dc8cd6581d53af8393c8](https://github.com/DipakGhodekar/number_mapper/commit/99c3a281156714d10ef6dc8cd6581d53af8393c8) -  Add property errors and number to NumberMapper

Need to Validate user input against the configuration of digits and alphabets.
If validation is added on the current structure of program, it will force program to pass a number as method parameters and it wont be good.
Now It's required to add number and errors as a property of NumberMapper class, this will simplify further changes.

**Commit 6** - [f70a0137bfb6b6731ae3005ffaac4e0335f266a9](https://github.com/DipakGhodekar/number_mapper/commit/f70a0137bfb6b6731ae3005ffaac4e0335f266a9) -  Validate Number
Validate User Input for numericality and configured numbers in yml file.

**Commit 7** - [56c2f9a8d11bc54dfe18642b70580949574479ba](https://github.com/DipakGhodekar/number_mapper/commit/56c2f9a8d11bc54dfe18642b70580949574479ba) - Add README file

**Commit 8,9** - [e97fdb41d44805405641f3acc9eda7df067beaea](https://github.com/DipakGhodekar/number_mapper/commit/e97fdb41d44805405641f3acc9eda7df067beaea) - Execute programme as terminal command with benchmark

**Commit 10** - [2fc9076427cf7d12b116c4a853a87b75aecd2e6c](https://github.com/DipakGhodekar/number_mapper/commit/e97fdb41d44805405641f3acc9eda7df067beaea) - Use Constant instead of YML file

I think this mapping is the configuration part and should not be part of the code. Constant is something which is not going change, but these mapping could be changed as per preference.
YML keep configuration separated from code and it can be updated without affecting the code.
These changes are committed in separate branch - use-constant-for-digit-to-alphabets-mapping
Pull Request: https://github.com/DipakGhodekar/number_mapper/pull/1
