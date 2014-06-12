### Importing SWC 
![](http://www.gamedistribution.com/images/api/1.JPG)

### Click import SWC file 
![](http://www.gamedistribution.com/images/api/2.JPG)

![](http://www.gamedistribution.com/images/api/3.JPG)

### Include Code
![](http://www.gamedistribution.com/images/api/4.JPG)

### Initialize the API
![](http://www.gamedistribution.com/images/api/5.JPG)

## Methods
	/**
	 * FGS Logger initializes the API.  You must do this first before anything else!
	 * @param	GameId			Your game id from GameDistribution
	 * @param	FGSId		Your game guid from GameDistribution
	 * @param	root		Should be root to detect the page
	 */		
	FGSLogger.Log(GameId:String, FGSId:String, root:DisplayObject); 		

	/**
	 * FGS Logger sends how many times 'PlayGame' is called. If you invoke 'PlayGame' many times, it increases 
	 * 'PlayGame' counter and sends this counter value. 
	 */		
	FGSLogger.PlayGame();

	/**
	 * FGS Logger sends how many times 'CustomLog' that is called related to given by _key name. If you invoke 
	 * 'CustomLog' many times, it increases 'CustomLog' counter and sends this counter value. 
	 * @param	key		Your custom key it should be maximum 10 chars
	 */		
	FGSLogger.CustomLog(Key:String);

	/**
	 * Sets the API to use SSL-only for all communication
	 */
	FGSLogger.SetSSL();

## Properties

	/**
	 * Set Blocked Screen Text.
	 */
	FGSLogger.BlockText = "Please visit our site www.GameDistribution.com";

	/**
	 * Check for blocking links.
	 */
	FGSLogger.EnableBlockLinksChecking = true;

	/**
	 * Show Banner.
	 */
	FGSLogger.EnableBanner = true;

	/**
	 * While cheking blocking links API gets domain list from server, If you are 
	 * ignoring network reachable to the server for any reason like no internet connection or 
	 * allownetworking state, your game always will work. GameInit() will be 
	 * Invoked by FGSEvent.ISALLOWED_LINKS 
	 */	
	FGSLogger.IgnoreNetworkReachable = true;

## Events

	/**
	 * Triggered by block links checking state
	 */
	FGSEvent.ISALLOWED_LINKS

	/**
	 * Triggered by your game localy running state
	 */
	FGSEvent.ISRUNNING_LOCAL

	/**
	 * Banner Showing state
	 */
	FGSEvent.ISBANNER_STARTED

	/**
	 * Banner Closed state
	 */
	FGSEvent.ISBANNER_CLOSED

## Examples

	/**
	 * Events Example
	 */

	// Game constructor
	public function Main() 
	{			
		// FGS					
		FGSLogger.addEventListener(FGSEvent.ISALLOWED_LINKS,onIsAllowedLinks);
		FGSLogger.addEventListener(FGSEvent.ISRUNNING_LOCAL,onIsRunningLocal);
		FGSLogger.addEventListener(FGSEvent.ISBANNER_CLOSED,onIsBannerClosed);
		FGSLogger.addEventListener(FGSEvent.ISBANNER_STARTED,onIsBannerStarted);
		FGSLogger.BlockText = "Please visit our site www.GameDistribution.com";
		FGSLogger.EnableBlockLinksChecking = true;
		FGSLogger.EnableBanner = true;								
		FGSLogger.IgnoreNetworkReachable = true;
		FGSLogger.Log("xxx","xxx",root);
		FGSLogger.EnabledDebug = true;	

		// Game Init. 
		GameInit();
	}

	private function onIsBannerClosed(e:FGSEvent):void
	{
		GameResume();	// You can resume your game		
	}
	
	private function onIsBannerStarted(e:FGSEvent):void
	{
		GamePause();	// You can stop or pause your game		
	}

	private function onIsAllowedLinks(e:FGSEvent):void
	{
		var isAllowedLinks:Boolean = Boolean(e.data);
		if (isAllowedLinks)
		{
			GameStop();	// If links are not blocked by web site, you can stop or pause your game		
		}
	}

	private function onIsRunningLocal(e:FGSEvent):void
	{
		var isRunningLocal:Boolean = Boolean(e.data);
		if (isRunningLocal)
		{
			trace("Game is locally running..");			
		}
	}