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
* void uv_deinit(uv_loop_t* loop, uv_handle_t* handle);
   * new; explicitly de-init handle so that loop can be closed correctly.
   * call before uv_loop_close() 

#### idle
* int uv_idle_init(uv_loop_t* loop, uv_idle_t* handle);
* int uv_idle_start(uv_idle_t* handle, uv_idle_cb cb);
* int uv_idle_stop(uv_idle_t* handle);

#### async
* int uv_async_init(uv_loop_t*, uv_async_t* async, uv_async_cb async_cb);
* int uv_async_send(uv_async_t* async);

#### fs
* int uv_fs_open(uv_loop_t* loop, uv_fs_t* req, const char* path, int flags,int mode, uv_fs_cb cb);
* int uv_fs_close(uv_loop_t* loop, uv_fs_t* req, uv_file file, uv_fs_cb cb);
* int uv_fs_read(uv_loop_t* loop, uv_fs_t* req, uv_file file, const uv_buf_t bufs[], unsigned int nbufs, int64_t offset, uv_fs_cb cb);
* int uv_fs_write(uv_loop_t* loop, uv_fs_t* req, uv_file file, const uv_buf_t bufs[], unsigned int nbufs, int64_t offset, uv_fs_cb cb);
* int uv_fs_stat(uv_loop_t* loop, uv_fs_t* req, const char* path, uv_fs_cb cb);
* int uv_fs_fstat(uv_loop_t* loop, uv_fs_t* req, uv_file file, uv_fs_cb cb);
* int uv_fs_fsync(uv_loop_t* loop, uv_fs_t* req, uv_file file, uv_fs_cb cb);
* int uv_fs_fdatasync(uv_loop_t* loop, uv_fs_t* req, uv_file file, uv_fs_cb cb);
* int uv_fs_unlink(uv_loop_t* loop, uv_fs_t* req, const char* path, uv_fs_cb cb);
* int uv_fs_ftruncate(uv_loop_t* loop, uv_fs_t* req, uv_file file, int64_t offset, uv_fs_cb cb);
* int uv_fs_rename(uv_loop_t* loop, uv_fs_t* req, const char* path, const char* new_path, uv_fs_cb cb);
* int uv_fs_futime(uv_loop_t* loop, uv_fs_t* req, uv_file file, double atime, double mtime, uv_fs_cb cb);
* int uv_fs_utime(uv_loop_t* loop, uv_fs_t* req, const char* path, double atime, double mtime, uv_fs_cb cb);
* void uv_fs_req_cleanup(uv_fs_t* req);
