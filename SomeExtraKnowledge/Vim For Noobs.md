

- i -> insert mode: khi cursor boi den ca ki tu tu no se insert TRUOC truoc
	- I: nhay cursor ve dau truoc khi tu dau va o insert mode
- a -> insert mode: khi cursor boi den ca ki tu tu no se insert SAUs truoc
	- A: nhay cursor ve cuoi ki tu cuoi va o insert mode
- o -> insert mode: newline va o insert mode

- w -> word: nhay den tu tiep theo, co phan biet voi ki tu db neu viet lien
	- W: di den cuoi tu luon bo qua ki tu
- b -> back: nhay den tu dang truoc (nguoc lai cua w)
	- B: di den cuoi tu luon bo qua ki tu
- e -> end: nhay de cuoi tu hien tai, truoc ki tu
	- E: di den cuoi cua tu, bo qua ki tu

- ^ or shift - : chu dau tien cua dong co dau tab
- $: di den cuoi dong
- 0: vi tri bat dau cua mot dong

- f + char: nhay den phan tu giong char dau tien SAU cursor
	- An ; thi no se nhay den ki tu giong thu 2, 3, ...
- F + char: nhay den phan tu giong char dau tien TRUOC cursor

- %: Neu dang o dau ngoac thi no se tudong nhay den ngoac con lai co cung cap voi no

- Number + j or k de nhay den dong do
	- j: dong number ben duoi
	- k dong number ben tren

- ciw: xoa het tu tai vi tri cursor
- ca + daungoac: xoa cap dau ngoac va cac tu trong no

- Khi co san cac ngoac {} [] () <> thi ci + daungoac: tu dong nhay vao ben trong ngoac do, neu ban dau trong ngoac co ki tu thi xoa het ki tu trong do

- boi den o visual mode + y: copy 
- p: paste

- ci + dấu ngoặc: bôi đen chữ trong dấu ngoặc 
- ca + dấu ngoặc: bôi đen chữ trong + dấu ngoặc 

- t + chữ: di chuyển đến trước chữ đó (gần giống f + chữ) 
	- T + chữ: tìm ngược lại 

- d + w: xoá chữ trước dấu ngoặc 
	- d + W: xoá cả chữ 
	- d + b 
	- d + B 
	- d + d: xoá cả dòng 
	- d f + chữ 
	- d t + chữ 
		→ Nói chung là d + các phím di chuyển 
	
- c + c: xoá dòng và insert

- *: tim tu giong voi tu o cursor va dich chuyen den no (di xuong)
- \#: tim tu giong voi tu o cursor va dich chuyen den no (di len)
-  / + tu + enter: tim tu giong voi tu can tim
	- n: di xuong
	- N: di len
- ? + tu + enter tim tu giong voi tu can tim
	- n: di len
	- N: di xuong
		-> Nguoc so voi / + tu

		`Do / + tu khong tim tu hoa nen neu muon tim tu hoa thi dung /+tu\c`

- :%s/word1/word2: replace w1 to w2
	![[Pasted image 20261119212005.png]]

- :s/w1/w2: replace w1 to w2 o dong cursor hien tai
	-> Co % thi thay doi het, khong co % chi thay doi o dong hien tai
- Them confirm o moi lan replace: :%s/w1/w2/c
- Xoa tat ca comment bang replace:
	![[Pasted image 20261119213054.png]]


- Cai Macro: Tim hieu sau tai gio luoi qua =))))))))

- Multi Cursor: ctrl + v -> boi den -> c -> Typing sth -> Esc

- Shift + j: xoa \n ben duoi
- Shift + k:

