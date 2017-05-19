# HOW TO START TO CREATE SERVICE PATTERN API ON APPLICATION LARAVEL 5.4

## Set Up AppServiceProvider
 `   
    public function register()
    {
        $this->app->bind('App\Src\Contract\KendaraanRepoInterface', 'App\Src\KendaraanRepo');
        $this->app->bind('App\Src\Contract\MemberRepoInterface', 'App\Src\MemberRepo');
        $this->app->bind('App\Src\Contract\TransactionRepoInterface', 'App\Src\TransactionRepo');
    }`

## RouteServiceProvider

`protected $namespace = 'App\ServicePattern';`

## and then set route.API


`Route::middleware('auth:api')->get('/user', function (Request $request) {
    return $request->user();
});
// Route::get('/katalogs', 'KendaraanService@getAll');
Route::resource('/kendaaran', 'KendaraanService');`