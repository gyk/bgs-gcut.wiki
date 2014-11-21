```Matlab
tic;StatInspector.visualizeConnections(connections,obj.bgStat.height,obj.bgStat.width);toc
tic;StatInspector.visualizeConnections(spHorz | spVert,obj.bgStat.height,obj.bgStat.width);toc

StatInspector.visualizeBgEdges(struct('vertical',vertical,'horizontal',horizontal), true);

StatInspector.visualizeBgEdges(struct(...
'vertical',vertical-obj.bgEdges.vertical > 0.025,...
'horizontal',horizontal-obj.bgEdges.horizontal > 0.025), true);
```

```Matlab
bgModel = BackgroundModel();
bgModel.bgStat = bgStat;
bgModel.bgEdges = bgEdges;
bgModel.connections = pixCon2d([bgStat.height, bgStat.width]);
```

```Matlab
CONFIG.addPaths();
pred = @(p) isequal(p.Partition, 'Train') && isequal(p.Trial,'3');
he = HEUtilities.select(pred);
HEUtilities.extractPoses(he, 'TRAIN');
```
