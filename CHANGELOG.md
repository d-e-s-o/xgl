Unreleased
----------
- Moved program validation out of `Program::new` into new
  `Program::validate` method
- Added `sys::TextureCompareMode::None` variant


0.3.0
-----
- Introduced `Framebuffer::builder` infrastructure
  - Removed `Framebuffer::with_depth_map` constructor
  - Introduced `Renderbuffer` type as possible `Framebuffer` attachment
- Changed `sys::Gl::set_framebuffer_depth_texture` to
  `sys::Gl::set_framebuffer_texture` accepting
  `sys::FramebufferAttachment` enum
- Added `TextureBuilder::empty` constructor
- Added `VertexArray::empty` constructor
- Added `sys::Gl::set_uniform_1f` method
- Added `sys::CullFace::Front` variant
- Added `sys::FrontFace::CounterClockWise` variant


0.2.2
-----
- Added `sys::Gl::set_uniform_4fv` method
- Added additional `sys::TextureFilter` variants
- Added `sys::TextureInternalFormat::RG8` and
  `sys::TexturePixelFormat::RG` variants


0.2.1
-----
- Added `sys::Gl::set_uniform_1fv` method
- Added `sys::Type::Short` variant


0.2.0
-----
- Moved functionality into `sys` module
  - Introduced `sys::Gl` trait defining lowest level interface
- Introduced `MatrixStack` type
- Introduced `Shader` and `Program` types
- Introduced `Texture` type and supporting infrastructure
- Introduced `VertexArray` and `VertexBuffer` types and associated
  functionality
- Introduced `Framebuffer` type
- Made various `enum` types non-exhaustive
- Added `sys::VertexBufferUsage` enum and adjusted
  `sys::Context::set_vertex_buffer_data` to require an instance
- Added `sys::Context::set_vertex_buffer_sub_data` method
- Renamed `PrimitiveTy` trait to `BuiltinType`
- Renamed `DrawType` enum to `Primitive`


0.1.0
-----
- Initial release
