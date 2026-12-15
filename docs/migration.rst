Migration from 0.x to 1.0
==========================

This guide covers the changes between pynng 0.x and 1.0, including new
features, breaking changes, and what you need to update in your code.

.. contents:: Topics
   :local:
   :depth: 1

Build System
------------

The build system has been completely replaced. This does **not** affect
users who install via ``pip install pynng`` (pre-built wheels are available
as before), but it matters if you build from source.

**What changed:**

- **Before (0.x):** setuptools with a custom CMake build step. CFFI
  bindings were handwritten.
- **Now (1.0):** `scikit-build-core`_ with pre-generated CFFI declarations in
  ``pynng/_nng_cdef.py`` (generated from NNG headers via `headerkit`_).

**Impact on users:**

- ``pip install pynng`` works exactly as before. No changes needed.
- Standard builds from source use the pre-generated CFFI declarations in
  ``pynng/_nng_cdef.py`` and only require a C compiler and CMake/Ninja.
  `headerkit`_ and ``libclang`` are only required when regenerating CFFI
  declarations or ``.pyi`` stubs from NNG headers (``PYNNG_USE_CACHED_CDEF=0``).

.. _scikit-build-core: https://scikit-build-core.readthedocs.io
.. _headerkit: https://github.com/axiomantic/headerkit

Async Ergonomics (New)
----------------------

pynng 1.0 adds first-class async support patterns that were not available in
0.x.

``async with`` (Context Manager)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Sockets and contexts can now be used as async context managers:

.. code-block:: python

    # New in 1.0
    async with pynng.Pair0(listen=address) as s:
        await s.asend(b"hello")

    # 0.x equivalent (still works)
    with pynng.Pair0(listen=address) as s:
        await s.asend(b"hello")

On ``Socket``, ``Context``, ``Dialer``, and ``Listener``, ``async with``
delegates directly to synchronous ``close()`` (because NNG's close is
non-blocking), so its runtime behavior is identical to ``with``. Its main
value is compatibility with ``contextlib.AsyncExitStack`` /
``AbstractAsyncContextManager`` and letting you share a single ``async with``
block with truly asynchronous resources such as :class:`~pynng.Rep0Service` or
Trio nurseries.

``async for`` (Message Iteration)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Iterate over incoming messages with a clean loop:

.. code-block:: python

    # New in 1.0
    async for msg in socket:
        print(msg)
    # Loop exits cleanly when socket is closed

Previously, you had to write your own loop with ``arecv()`` and catch
:class:`~pynng.Closed` manually.

``aclose()``
^^^^^^^^^^^^

Explicit async close for consistency with Python's async resource management
conventions:

.. code-block:: python

    await socket.aclose()

This delegates to the synchronous ``close()`` since NNG's close is
non-blocking, but having ``aclose()`` available makes pynng compatible with
protocols that expect async cleanup (e.g., ``aclose()`` on async generators).

``Rep0Service`` (Concurrent Async Service)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

pynng 1.0 introduces :class:`~pynng.Rep0Service` for high-level concurrent
request/reply handling. Instead of manually creating sockets and multiplexing
contexts across worker tasks, ``Rep0Service`` manages a worker context pool behind
a simple ``async for`` loop:

.. code-block:: python

    async with pynng.Rep0Service("tcp://0.0.0.0:5555", workers=4) as service:
        async for request in service:
            await request.reply(b"echo: " + request.data)

Pipe Event Streaming (``pipe_events()``)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Monitor connections and disconnections asynchronously using
:meth:`Socket.pipe_events() <pynng.Socket.pipe_events>`:

.. code-block:: python

    async for event in socket.pipe_events():
        print(f"Pipe {event.pipe} event: {event.event_type}")

Batch Subscriptions (``Sub0``)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

:class:`~pynng.Sub0` now supports batch topic subscription and inspection:

- :meth:`~pynng.Sub0.subscribe_all`: Subscribe to multiple topics at once.
- :meth:`~pynng.Sub0.unsubscribe_all`: Clear all active subscriptions.
- :attr:`~pynng.Sub0.subscriptions`: Read active subscriptions as a ``frozenset``.

Safety Improvements
-------------------

Several bug fixes improve safety and error handling:

**Proper error checking in option setters:**

In 0.x, ``_setopt_size`` and ``_setopt_ms`` silently ignored errors from the
NNG C library. In 1.0, these now call ``check_err()`` and raise
:class:`~pynng.NNGException` on failure. If you were relying on setting
invalid option values silently, your code will now raise exceptions.

**Better error messages:**

- ``Message._buffer`` now raises :class:`~pynng.MessageStateError` after a
  message has been sent, instead of returning ``None`` (which caused
  confusing ``TypeError`` in downstream code).
- The error message for write-only options now correctly says "is write-only"
  instead of the misleading "cannot be set."

**Thread-safe pipes property:**

The :attr:`Socket.pipes <pynng.Socket.pipes>` property is now protected by a
lock, making it safe to access from multiple threads, including
free-threaded Python 3.14t/3.15t.

**Fork safety:**

Calling socket, context, message, or async I/O operations after ``os.fork()``
now raises ``RuntimeError`` instead of panicking inside NNG's non-fork-safe C
state.

**Interpreter shutdown & finalization guards:**

``nng_fini()`` at process exit is disabled by default
(``nng_fini_at_exit = False``; call :func:`pynng.nng_fini` explicitly when
needed), and ``__del__`` methods on :class:`~pynng.Socket`,
:class:`~pynng.Context`, and :class:`~pynng.TLSConfig` guard against teardown
order issues during interpreter shutdown.

**TLSConfig fixes:**

- ``AUTH_MODE_NONE`` (value 0) is now correctly applied in the constructor.
  In 0.x, the falsy value ``0`` caused the ``if auth_mode:`` check to skip
  it.
- ``set_server_name(None)`` now raises a clear ``ValueError`` instead of
  passing ``None`` to the C library.

Breaking Changes
----------------

Most pynng 0.x code will work without changes in 1.0. The following changes
may require updates:

**Python 3.10+ required:**

pynng 1.0 drops Python < 3.10 and supports Python 3.10–3.15, free-threaded
CPython (3.14t/3.15t), and PyPy 3.11.

**Forked child processes raise ``RuntimeError``:**

NNG is not fork-safe. Inherited sockets, contexts, messages, or async I/O
operations accessed in a ``fork()`` child process now raise ``RuntimeError``
instead of triggering a C panic. Use ``multiprocessing.set_start_method("spawn")``
if spawning child processes.

**Option setter errors are no longer silent:**

If your code set options to invalid values and relied on the error being
silently swallowed, it will now raise :class:`~pynng.NNGException`. Fix by
ensuring option values are valid.

**Message buffer access after send:**

Accessing ``Message._buffer`` after a message has been sent now raises
:class:`~pynng.MessageStateError` instead of returning ``None``. If your
code was checking for ``None`` as a sentinel, update it to catch
``MessageStateError`` instead (or avoid accessing the message after sending).

**Synchronous ``recv()`` and ``Surveyor0`` state checks:**

Blocking ``recv()`` / ``recv_msg()`` / ``recv_into()`` keep a single receive
in flight until completion, timeout, or Ctrl-C instead of canceling and
restarting every 100 ms. In addition, :class:`~pynng.Surveyor0` now tracks active
surveys and raises :class:`~pynng.BadState` if ``recv()`` or ``arecv()`` is
called without an active survey (or :class:`~pynng.Timeout` once after
``survey_time`` expires, then :class:`~pynng.BadState`).

**``nng_fini()`` at exit disabled by default:**

``pynng.nng_fini_at_exit`` now defaults to ``False`` to avoid atexit crashes
with live Python objects; call :func:`pynng.nng_fini` explicitly if your
application requires deterministic teardown at shutdown.

New Features Summary
--------------------

- Bundled NNG v2 coexistence via ``pynng.v2`` (NNG v2.1.0 with DTLS 1.2/1.3)
  alongside NNG v1 (v1.12.5)
- Pluggable TLS engines at build time via ``PYNNG_TLS_ENGINE`` (``mbed``,
  ``wolf``, ``openssl``, or ``none``)
- PEP 484 type annotations, PEP 561 ``py.typed`` marker, and ``_nng.pyi`` /
  ``_nng_v2.pyi`` type stubs
- Non-blocking ``*_nowait()`` methods (``recv_nowait()``, ``send_nowait()``,
  ``recv_msg_nowait()``, ``send_msg_nowait()``, ``recv_into_nowait()``)
- Zero-copy buffer protocol support (``recv_into()``, ``arecv_into()``, and
  sending ``memoryview`` / ``bytearray`` payloads)
- Wait-free C11 MPSC completion queue engine for ``asyncio``
- ``async with`` support for :class:`~pynng.Socket`, :class:`~pynng.Context`,
  :class:`~pynng.Dialer`, and :class:`~pynng.Listener`
- ``async for`` iteration over received messages
- ``aclose()`` method for async resource cleanup
- High-level concurrent service: :class:`~pynng.Rep0Service` and :class:`~pynng.Request`
- Async pipe event streaming: :meth:`~pynng.Socket.pipe_events` and :class:`~pynng.PipeEventStream`
- Async survey helper: :meth:`~pynng.Surveyor0.asurvey`
- Batch Pub/Sub topic management: :meth:`~pynng.Sub0.subscribe_all`, :meth:`~pynng.Sub0.unsubscribe_all`, and :attr:`~pynng.Sub0.subscriptions`
- Raw socket classes (``Raw*``) and forwarding proxies (:func:`~pynng.device`,
  :func:`~pynng.adevice`)
- Message header inspection and mutation (:attr:`~pynng.Message.header`,
  ``header_insert()``, ``header_append()``, ``header_trim()``,
  ``header_chop()``)
- Runtime statistics helpers (:func:`~pynng.stats`, :func:`~pynng.socket_stats`,
  :meth:`~pynng.Socket.stat`)
- Abstract socket transport (``abstract://``) for Linux
- Improved TLS configuration with proper ``AUTH_MODE_NONE`` handling
- Better error messages throughout
- Thread-safe :attr:`~pynng.Socket.pipes` property

Upgrade Checklist
-----------------

1. **Check Python version:** Ensure your environment runs Python >= 3.10.
2. **Install:** ``pip install pynng>=1.0`` works as before.
3. **Check ``multiprocessing`` start method:** If you use ``multiprocessing``
   with ``fork``, switch to ``spawn`` before creating or sharing sockets.
4. **Test your code:** Run your test suite. Most code will work without
   changes.
5. **Check for silent option errors:** If you see new
   :class:`~pynng.NNGException` during option setting, fix the invalid
   values.
6. **Check for Message access after send:** If you see
   :class:`~pynng.MessageStateError`, stop accessing message data after
   sending.
7. **Optional improvements:** Consider adopting ``async with``, ``async for``,
   ``aclose()``, or :class:`~pynng.Rep0Service` for async workloads.
8. **Building from source:** Standard source builds only require a C compiler
   and CMake/Ninja (``headerkit`` and ``libclang`` are only needed when
   regenerating bindings with ``PYNNG_USE_CACHED_CDEF=0``).
