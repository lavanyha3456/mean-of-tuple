# mean-of-tuple

tpl=eval(input("enter tuple:"))
length=len(tpl)
mean=sum=0
for i in range(0,length):
    sum+=tpl[i]
mean=sum/length
print("given tuple is:",tpl)
print("the mean of the given tuple is:",mean)



output:
enter tuple:(2,4,6,8)
given tuple is: (2, 4, 6, 8)
the mean of the given tuple is: 5.0
