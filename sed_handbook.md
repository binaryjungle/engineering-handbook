sed 's/pune/PUNE/' sed_file.txt

sed 's;pune;PUNE;' sed_file.txt

sed -n 's/pune/PUNE/' sed_file.txt
sed -n 's/chennai/CHENNAI/; s/pune/PUNE/p' sed_file.txt
sed 's/i/I/2' sed_file.txt
sed 's/i/I/g' sed_file.txt

e for editing
sed -e 's/pune/PUNE/; s/chennai/CHENNAI/' sed_file.txt 
sed -e 's/pune/PUNE/' -e  's/chennai/CHENNAI/' sed_file.txt
sed -e 's/pune/PUNE/' -f commands.sed sed_file.txt


sed 's/i/I/2w outputsed' sed_file.txt

number and string addressing
sed '2s/i/I/' sed_file.txt

sed '2{s/ma/MA; s/pune/PUNE/;}' sed_file.dat

sed '2,6s/i/I/' sed_file.txt
sed '2,$s/i/I/' sed_file.txt 
sed '/pune/s/ma/MA/' sed_file.txt 


sed 'd' sed_file.txt
sed '1d' sed_file.txt'
sed '3,,6d' sed_file.txt
sed '4,$d' sed_file.txt
sed '/word/d' sed_file.txt

sed 'i\added row\row2' sedFile.txt
sed '1i\added row\row2' sedFile.txt
sed '2,4i\added row\row2' sedFile.txt
sed '3,$/i\added row\row2' sedFile.txt
sed '/i\added row\row2' sedFile.txt

