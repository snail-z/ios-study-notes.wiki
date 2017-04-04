        
```objc
        _flowLayout = [[UICollectionViewFlowLayout alloc] init];
        // 水平滚动
        _flowLayout.scrollDirection = UICollectionViewScrollDirectionHorizontal;
        // 设置最小行间距
        _flowLayout.minimumLineSpacing = layout.itemSpacing;
        // 设置垂直间距
        _flowLayout.minimumInteritemSpacing = 0;
        // 定义大小
        _flowLayout.itemSize = layout.itemSize;
        // 设置边距
        _flowLayout.sectionInset = layout.itemEdgeInsets;
```