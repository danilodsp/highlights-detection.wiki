In the channel V, we select the pixels above of the thresold:

![f1],

where ![f2] is a weighting of standard deviation with value constant equal to 1.5. In the channel S, we also select the pixels below of the threshold:

![f3],

where ![f4] is a weighting of standard deviation with value constant equal to 1.

The intersection between ![f5] and ![f6] are the pixels with highlights using method 1.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=L_{v}=\mu_{v}%2BK_{1}\sigma_{v}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=K_{1}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=L_{s}=\mu_{s}-K_{2}\sigma_{s}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=K_{2}
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=L_{v}
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=L_{s}