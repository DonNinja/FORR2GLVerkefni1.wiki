1. Game Loop er notuð til þess að uppfæra leikinn, og sýna leikinn á skjánum hún heldur stöðugt áfram að uppfæra leikinn jafnvel þótt notandi er ekki að ýta á neitt, því það þarf samt að uppfæra status hjá öllu hinu, hvort að það sé bolti eða óvinur. Það telur tímann sem tekur á milli uppfæringa til þess að stjórna hvernig leikurinn spilar og er notað í alls konar leikjum, það er hægt að setja upp helling af reglum fyrir loopuna til þess að sjá til að hún fer ekki að sýna eitthvað á skjánum áður en að leikurinn finnur kóðann fyrir þann hlut.

2. Hreyfingu í tölvuleik er hægt að fá með sömu reikningsbrögðum og við notum í raunveruleikanum.

`acceleration = force / mass`

`change in position = velocity * current time`

`change in velocity = acceleration * current time`

Þannig þegar við setjum þetta í kóða vinnur það svona:

    double t = 0.0; <-- t = time
    float dt = 1.0f; <-- dt = delta time/current time

    float velocity = 0.0f;
    float position = 0.0f;
    float force = 10.0f;
    float mass = 1.0f;

    while ( t <= 10.0 )
    {
        position = position + velocity * dt;
        velocity = velocity + ( force / mass ) * dt;
        t += dt;
    }
^^ while loopan bætir á hraða og stöðu fyrir hverja "sekúndu" eða time

Þegar þessi kóði er keyrður þá virkar hraði og staða svona:
 
    t=0:    position = 0      velocity = 0
    t=1:    position = 0      velocity = 10
    t=2:    position = 10     velocity = 20
    t=3:    position = 30     velocity = 30
    t=4:    position = 60     velocity = 40
    t=5:    position = 100    velocity = 50
    t=6:    position = 150    velocity = 60
    t=7:    position = 210    velocity = 70
    t=8:    position = 280    velocity = 80
    t=9:    position = 360    velocity = 90
    t=10:   position = 450    velocity = 100
3. 

4. [Myndband að leik](https://youtu.be/gnhjBepMJpY)