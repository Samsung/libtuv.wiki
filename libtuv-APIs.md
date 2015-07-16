#### loop
* int uv_loop_init(uv_loop_t* loop);
* int uv_loop_close(uv_loop_t* loop);
* uv_loop_t* uv_default_loop(void);
* int uv_run(uv_loop_t* loop, uv_run_mode mode);
* void uv_update_time(uv_loop_t*);
* uint64_t uv_now(const uv_loop_t*);

#### handle
* void uv_ref(uv_handle_t*);
* void uv_unref(uv_handle_t*);
* int uv_is_active(const uv_handle_t* handle);
* void uv_close(uv_handle_t* handle, uv_close_cb close_cb);

#### idle
* int uv_idle_init(uv_loop_t* loop, uv_idle_t* handle);
* int uv_idle_start(uv_idle_t* handle, uv_idle_cb cb);
* int uv_idle_stop(uv_idle_t* handle);

#### async
* int uv_async_init(uv_loop_t*, uv_async_t* async, uv_async_cb async_cb);
* int uv_async_send(uv_async_t* async);



