```Matlab
format long
h = 5;
w = 3;
ns = [500, 400, 600];
a = randn(h, w, ns(1));
b = randn(h, w, ns(2));
c = randn(h, w, ns(3));

mean_ = @(x) mean(x, ndims(x));
std_ = @(x) std(x, [], ndims(x));
means = {mean_(a), mean_(b), mean_(c)};
stds = {std_(a), std_(b), std_(c)};


[mean1, std1] = modelStaticBgStat(means, stds, ns)

abc = reshape([a(:); b(:); c(:)], [h, w, sum(ns)]);

mean0 = mean_(abc)
std0 = std_(abc)
format short
```

- - - -

```Matlab
for i = 1:numel(hes)
	for c = {'C1', 'C2', 'C3'}
		c = c{1};
		fprintf('%i %s\n', i, c);
		he = hes(i);
		vs = VideoStream('heData', he, 'camera', c);
		vs.modelBackground();
	end
end

for cam = {'C1', 'C2', 'C3'}
	cam = cam{1};
	fprintf('\n=> Static background modelling from camera %s...\n', cam);
	stBgStat = modelStaticBgStat(cam);
	save(fullfile(CONFIG.BG_PATH, sprintf('Background_(%s).mat', cam)), ...
		'stBgStat');
end

for cam = {'C1', 'C2', 'C3'}
	cam = cam{1};
	fprintf('\n=> Static background modelling from camera %s...\n', cam);

	matPath = fullfile(CONFIG.BG_PATH, sprintf('Background_(%s).mat', cam));
	load(matPath);
	[stBgStat.height, stBgStat.width] = size(stBgStat.meanH);
	save(matPath, 'stBgStat');
end
```

	function overwriteConfig()
		src = 'CONFIG-sample.m';
		dst = 'CONFIG.m';

		fprintf('\nCopy %s to %s?\n', src, dst);
		resp = input('Type Yes to confirm:\n', 's');
		if isequal(resp, 'Yes')
			copyfile(src, dst);
			fprintf('Copied!\n');
		end
	end