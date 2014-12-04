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