##  ScrollView lines going under navigation and/or tab bar in the ScrollView controller
If the controller your UIScrollView is embedded in 
* has automaticallyAdjustsScrollViewInsets set to YES
* has edgesForExtendedLayout the default value UIRectEdgeAll
* has visible tab bar and/or navigation bar  
than the default implementation of SSPullToRefreshView will not consider this scenario, everythings seems to be normal till the first pulldown action triggered, after that the top and the bottom lines of the scrollview will go under the navigation and/or the tabbar.
One workaround can be to turning off automaticallyAdjustsScrollViewInsets in the controller and pre-set the contentInset for the scrollview, like:

> 
>    ...  
>    CGSize tabBarSize = [[[self tabBarController] tabBar] bounds].size;  
>    CGSize navBarSize = self.navigationController.navigationBar.frame.size;  
>    self.tableView.contentInset = UIEdgeInsets { navBarSize.height, 0, tabBarSize.height, 0 };          
>    mPullToRefreshView = [[SSPullToRefreshView alloc] initWithScrollView:self.tableView delegate:self];  
>    ...   
