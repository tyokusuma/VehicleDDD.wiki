`
     

        return response()->json([
          'status'=>'success',
          'DATABASE'=>$result->toArray(),
        ]);
      }
      public function delete($id)
      {
        $delete = $this->repo;
        $result = $this->repo->find($id);
        $result->destroy($id);

        return response()->json([
          'status'=> 'succes',
        ]);
      }
  }

#  how to start service be API on aplication LARAVEL 5.4
## Set Up AppServiceProvider

 

      public function index(){
        $result = $this->repo->getAll();

        return response()->json([
          'status'=>'success',
          'DATABASE'=>$result->toArray(),
        ]);
      }
      public function delete($id)
      {
        $delete = $this->repo;
        $result = $this->repo->find($id);
        $result->destroy($id);

        return response()->json([
          'status'=> 'succes',
        ]);
      }
  }

## RouteServiceProvider

`protected $namespace = 'App\ServicePattern';`

## and then set route.API


`Route::middleware('auth:api')->get('/user', function (Request $request) {
    return $request->user();
});
// Route::get('/katalogs', 'KendaraanService@getAll');
Route::resource('/kendaaran', 'KendaraanService');`