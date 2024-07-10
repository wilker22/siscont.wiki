rotas para o servidor compartilhado:

Livewire::setScriptRoute(function ($handle) {
    return Route::get('/public/vendor/livewire/livewire.js', $handle);
});

Livewire::setUpdateRoute(function ($handle) {
    return Route::post('/public/vendor/livewire/update', $handle);
});


Livewire 3: Solving 404 error on livewire/update without access to server configuration](https://github.com/livewire/livewire/discussions/7915#top)
#7915
https://github.com/livewire/livewire/discussions/7915