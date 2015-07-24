### Importing SWC 
![](http://www.gamedistribution.com/images/api/1.JPG?t=1)

### Click import SWC file 
![](http://www.gamedistribution.com/images/api/2.JPG?t=1)

### Include Code
![](http://www.gamedistribution.com/images/api/4.JPG?t=1)

### Initialize the API
![](http://www.gamedistribution.com/images/api/5.JPG?t=1)

## Methods
	/**
	 * Logger initializes the API.  You must create GDApi first before doing anything else. 
	 * It is a singleton class.
	 * @param	gID		Your game id from GameDistribution
	 * @param	guid		Your game guid from GameDistribution
	 * @param	root		Should be root to detect the page
	 */		
        GDLogger({gid:gID,userid : guid, root : DisplayObject});

	/**
	* API sends how many times 'Play Button' is clicked. If you invoke 'PlayGame' many times, 
	 * it increases 'PlayGame' counter and sends this counter value. 
	*/				
	PlayGame();

	/**
	 * API sends how many times 'CustomLog' that is called related to given by _key name. 
	 * If you invoke 'CustomLog' many times, it increases 'CustomLog' counter and 
	 * sends this counter value. 
	 */		
	 * @param	_key		Your custom key it should be maximum 10 chars
	 */		
	CustomLog(_key:String);

	/**
	 * API reshows banner. For example you need to show banner 
	 * before starting a level, you can call ShowBanner({_key:"level1"}), 
	 * if you need to show sample banner for ONLY test purpose, 
	 * call ShowBanner({test:true})
	 */		
	 * @param	_key		It should be maximum 10 chars
	 */		
	ShowBanner({_key:"keyword"});

	/**
	 * It closes Banner
	 */
	CloseBanner();

	/**
	 * Sets the API to use SSL-only for all communication
	 */
	SetSSL();

## Properties

	/**
	 * Set Blocked Screen Text.
	 */
	BlockText = "Please visit our site www.GameDistribution.com";

## Events

	/**
	 * Triggered by block links checking state
	 */
	GDEvent.SITE_NOTALLOWED

	/**
	 * Triggered by your game localy running state
	 */
	GDEvent.RUNNING_LOCAL

	/**
	 * Banner is started
	 */
	GDEvent.BANNER_STARTED

	/**
	 * Banner is closed
	 */
	GDEvent.BANNER_CLOSED

	/**
	 * API is not loaded
	 */
	GDEvent.API_NOTLOADED

## Examples

	/**
	 * Events Example
	 */

	// Game constructor
	public function Main() 
	{			
		// GD Analytics			
		var GdAPI = new GDLogger({gid:"1e913e1b06ead0b66e30b6867bf63549",userid : "82b343c2-7535-41f8-a620-c518e96de8f6-s1", root : root});
		GdAPI.BlockText = "Please visit our site <a href='www.gamedistribution.com'>www.gamedistribution.com</a>";				
		GdAPI.addEventListener(GDEvent.BANNER_CLOSED,onBannerClosed);
		GdAPI.addEventListener(GDEvent.BANNER_STARTED,onBannerStarted);
		GdAPI.addEventListener(GDEvent.SITE_NOTALLOWED,onIsAllowedLinks);
		GdAPI.addEventListener(GDEvent.RUNNING_LOCAL,onIsRunningLocal);
		GdAPI.addEventListener(GDEvent.API_NOTLOADED,onApiNotLoaded);
		GdAPI.EnabledDebug = true;	
			
		// Game Init. 
		GameInit();
	}

	private function onApiNotLoaded(e:Event):void
	{
		GameResume();	// When API is not loaded, resume game.		
	}

	private function onBannerClosed(e:Event):void
	{
		GameResume();	// You can resume your game		
	}
	
	private function onBannerStarted(e:Event):void
	{
		GamePause();	// You can stop or pause your game		
	}

	private function onIsAllowedLinks(e:Event):void
	{
		GameStop();	// If links are not blocked by web site, you can stop or pause your game		
	}

	private function onIsRunningLocal(e:Event):void
	{
		trace("Game is locally running..");			
	}

## Example for showing Banner

	/**
	 * Banner Example
	 * Bu method ile level aralarında yada isteğe bağlı bir zamanda banner gösterimini yapabilirsiniz.
	 * Banner gösterimi olduğu durumda GDEvent.BANNER_STARTED event'i tetiklenir ve bu sayede oyunuzu durdurabilirsiniz.
	 * Banner'ın gösterimi otomatik olarak yada kullanıcı tarafından kapatılmasıyla GDEvent.BANNER_CLOSED
	 * event'i tetiklenir ve oyununuza kaldığınız yerden devam etmesini sağlayabilirsiniz.
	 * ShowBanner method'unun kullanılması her zaman Banner gösterimi yapacağı anlamına gelmez.
	 * Sizin belirlediğiniz sürenin sonunda Banner gösterimi yapılacaktır. Mesela, Banner gösterim
	 * süresini 1 dakika yapmanız durumunda, ShowBanner method'u çağırılsa bile bir sonraki gösterim
	 * belirtiğiniz zaman sonra tekrar ShowBanner method'unun çağırılmasıyla gösterilecektir.
	 * Bu zaman süresi ayarını, Preroll gösterim durumunu http://analytics.gamedistribution.com 'dan 
	 * yapabilirsiniz.  	 
	 */

	private function ShowLevelBanner(level:int):void
	{
		GdAPI.ShowBanner({_key:"level"+level});		
	}