Your solution file either prints output to the console (e.g. through the print() function, or it fails to run (e.g. throws an error). You must make sure that the py or ipynb file which you submit does not have errors. The output we received from the ipthon interpretor was: 


---------------------------------------------------------------------------

gaierror                                  Traceback (most recent call last)

/opt/conda/lib/python3.5/urllib/request.py in do_open(self, http_class, req, **http_conn_args)

   1253             try:

-> 1254                 h.request(req.get_method(), req.selector, req.data, headers)

   1255             except OSError as err: # timeout error



/opt/conda/lib/python3.5/http/client.py in request(self, method, url, body, headers)

   1105         """Send a complete request to the server."""

-> 1106         self._send_request(method, url, body, headers)

   1107 



/opt/conda/lib/python3.5/http/client.py in _send_request(self, method, url, body, headers)

   1150             body = _encode(body, 'body')

-> 1151         self.endheaders(body)

   1152 



/opt/conda/lib/python3.5/http/client.py in endheaders(self, message_body)

   1101             raise CannotSendHeader()

-> 1102         self._send_output(message_body)

   1103 



/opt/conda/lib/python3.5/http/client.py in _send_output(self, message_body)

    933 

--> 934         self.send(msg)

    935         if message_body is not None:



/opt/conda/lib/python3.5/http/client.py in send(self, data)

    876             if self.auto_open:

--> 877                 self.connect()

    878             else:



/opt/conda/lib/python3.5/http/client.py in connect(self)

   1251 

-> 1252             super().connect()

   1253 



/opt/conda/lib/python3.5/http/client.py in connect(self)

    848         self.sock = self._create_connection(

--> 849             (self.host,self.port), self.timeout, self.source_address)

    850         self.sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)



/opt/conda/lib/python3.5/socket.py in create_connection(address, timeout, source_address)

    692     err = None

--> 693     for res in getaddrinfo(host, port, 0, SOCK_STREAM):

    694         af, socktype, proto, canonname, sa = res



/opt/conda/lib/python3.5/socket.py in getaddrinfo(host, port, family, type, proto, flags)

    731     addrlist = []

--> 732     for res in _socket.getaddrinfo(host, port, family, type, proto, flags):

    733         af, socktype, proto, canonname, sa = res



gaierror: [Errno -2] Name or service not known



During handling of the above exception, another exception occurred:



URLError                                  Traceback (most recent call last)

/home/marker/grader/assignment2_student_solution.py in <module>()

      7 

      8 uri = 'https://raw.githubusercontent.com/irJERAD/Intro-to-Data-Science-in-Python/master/MyNotebooks/olympics.csv'

----> 9 df = pd.read_csv(uri, index_col = 0, skiprows = 1)

     10 

     11 



/opt/conda/lib/python3.5/site-packages/pandas/io/parsers.py in parser_f(filepath_or_buffer, sep, delimiter, header, names, index_col, usecols, squeeze, prefix, mangle_dupe_cols, dtype, engine, converters, true_values, false_values, skipinitialspace, skiprows, skipfooter, nrows, na_values, keep_default_na, na_filter, verbose, skip_blank_lines, parse_dates, infer_datetime_format, keep_date_col, date_parser, dayfirst, iterator, chunksize, compression, thousands, decimal, lineterminator, quotechar, quoting, escapechar, comment, encoding, dialect, tupleize_cols, error_bad_lines, warn_bad_lines, skip_footer, doublequote, delim_whitespace, as_recarray, compact_ints, use_unsigned, low_memory, buffer_lines, memory_map, float_precision)

    560                     skip_blank_lines=skip_blank_lines)

    561 

--> 562         return _read(filepath_or_buffer, kwds)

    563 

    564     parser_f.__name__ = name



/opt/conda/lib/python3.5/site-packages/pandas/io/parsers.py in _read(filepath_or_buffer, kwds)

    299     filepath_or_buffer, _, compression = get_filepath_or_buffer(

    300         filepath_or_buffer, encoding,

--> 301         compression=kwds.get('compression', None))

    302     kwds['compression'] = (inferred_compression if compression == 'infer'

    303                            else compression)



/opt/conda/lib/python3.5/site-packages/pandas/io/common.py in get_filepath_or_buffer(filepath_or_buffer, encoding, compression)

    306 

    307     if _is_url(filepath_or_buffer):

--> 308         req = _urlopen(str(filepath_or_buffer))

    309         if compression == 'infer':

    310             content_encoding = req.headers.get('Content-Encoding', None)



/opt/conda/lib/python3.5/urllib/request.py in urlopen(url, data, timeout, cafile, capath, cadefault, context)

    161     else:

    162         opener = _opener

--> 163     return opener.open(url, data, timeout)

    164 

    165 def install_opener(opener):



/opt/conda/lib/python3.5/urllib/request.py in open(self, fullurl, data, timeout)

    464             req = meth(req)

    465 

--> 466         response = self._open(req, data)

    467 

    468         # post-process response



/opt/conda/lib/python3.5/urllib/request.py in _open(self, req, data)

    482         protocol = req.type

    483         result = self._call_chain(self.handle_open, protocol, protocol +

--> 484                                   '_open', req)

    485         if result:

    486             return result



/opt/conda/lib/python3.5/urllib/request.py in _call_chain(self, chain, kind, meth_name, *args)

    442         for handler in handlers:

    443             func = getattr(handler, meth_name)

--> 444             result = func(*args)

    445             if result is not None:

    446                 return result



/opt/conda/lib/python3.5/urllib/request.py in https_open(self, req)

   1295         def https_open(self, req):

   1296             return self.do_open(http.client.HTTPSConnection, req,

-> 1297                 context=self._context, check_hostname=self._check_hostname)

   1298 

   1299         https_request = AbstractHTTPHandler.do_request_



/opt/conda/lib/python3.5/urllib/request.py in do_open(self, http_class, req, **http_conn_args)

   1254                 h.request(req.get_method(), req.selector, req.data, headers)

   1255             except OSError as err: # timeout error

-> 1256                 raise URLError(err)

   1257             r = h.getresponse()

   1258         except:



URLError: <urlopen error [Errno -2] Name or service not known>