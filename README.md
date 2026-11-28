# calculator
this application can use calculatore from now to here
from tkinter import *
zak=Tk()
zak.title("calculator")
zak.geometry("300x400")
zak.configure(bg="BLACK")
button=Entry(zak,border=10 , fg ="black", font="arial", width=20 )
button.pack()

#hadi dyal lbottonat
butt1=Button(zak, text="7" , bg=" white" , fg="black" , width=2 , height=4)
butt1.place(X=10 , Y=3)











zak.mainloop()
