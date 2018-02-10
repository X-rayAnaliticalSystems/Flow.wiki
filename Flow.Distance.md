# Расчет расстояния от источника, на котором фиксируются заданные концентрации взвеси.Flow.Distance
## Входные параметры
* крупность, мм
* доля частиц заданной крупности в общей массе, %
* Глубина водоема, м
* Скорость течения, м/с
* Поперечная длина фронта, м
`

def distance(u,p,h,v,Bd): # finess,quant, deep, velocity, front
    
    C=18.5*pow(I,-0.1) # coefficient
    N=((0.7*C+6)*C)/g # coeffitient
    S_in1=p*1000*(0.3*N*v*v)/h # initial turbidity 
    E=0.0002*m.exp(59*u)#coefficient of hydraulic fineness of particles
    #print(C,N,S_in1,E)
    x=0
    Xk=[]#distance
    while x<x_max:
        #print(0.01*S_in1*m.exp(-Bd*(u+K*E)*x/v))
        if (0.01*S_in1*m.exp(-Bd*(u+K*E)*x/v)<0.01):break
        Xk.append(x)
        x=x+0.1
    return Xk` 