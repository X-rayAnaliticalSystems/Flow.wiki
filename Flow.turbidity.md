# Flow.turbidity.Расчет концентраций взвеси
`
def turbidity(u,p,h,v,Bd): # finess,quant, deep, velocity, front
    
    C=18.5*pow(I,-0.1) # coefficient
    N=((0.7*C+6)*C)/g # coeffitient
    S_in1=p*1000*(0.3*N*v*v)/h # initial turbidity 
    E=20*m.exp(u)#coefficient of hydraulic fineness of particles
    x=0
    Sk=[]#turbidity
    while x<x_max:# first
        if (0.01*S_in1*m.exp(-Bd*(u+K*E)*x/v)<0.01):break
        Sk.append(0.01*S_in1*m.exp(-Bd*(u+K*E)*x/v))
        x=x+0.1
    return Sk` 