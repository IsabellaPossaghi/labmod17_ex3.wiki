1) Come per il lavabo, inizio la modellazione partendo da un Box. Imposto il numero dei Width Segments e Length Segments a 2, per facilitare la creazione successiva del foro della vasca per lo scarico dell’acqua e quello di sicurezza per la fuoriuscita dell'acqua.

![a](https://github.com/IsabellaPossaghi/labmod17_ex3/blob/master/img/tutorial/a.png)

2) Utilizzando il modificatore Edit Poly modifico la forma del parallelepipedo, rendendolo asimmetrico con uno dei due lati inferiori più corto dell'altro. Elimino le facce che costituiscono la superficie superiore. Successivamente utilizzo Swift Loop per creare le facce che verranno modificate per creare la superficie d'appoggio superiore della vasca, una volta selezionate utilizzo Extrude. Utilizzo ancora Swift loop per creare degli Edges di supporto per gli angoli della vasca (Serviranno per il Turbosmooth), e imposto la loro opzione Crease a 1.

![](https://github.com/IsabellaPossaghi/labmod17_ex3/blob/master/img/tutorial/b.png)

3) Collego il vertice centrale delle superfici che avranno i fori con i vertici di ogni angolo, poi seleziono quello centrale ed utilizzo il comando Chamfer per creare la figura che occuperà il posto del foro.

![](https://github.com/IsabellaPossaghi/labmod17_ex3/blob/master/img/tutorial/c.png)

4) Ripeto il procedimento applicato nella modellazione del foro del lavabo ai due della vasca con Edit Poly ed Extrude.

![](https://github.com/IsabellaPossaghi/labmod17_ex3/blob/master/img/tutorial/d.png)

5) Applico il comando Turbosmooth

![](https://github.com/IsabellaPossaghi/labmod17_ex3/blob/master/img/tutorial/e.png)

