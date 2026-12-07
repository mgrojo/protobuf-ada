all:
	mkdir -p src/gen
	protoc --proto_path=src --ada_out=src/gen unittest_import_public.proto
	protoc --proto_path=src --ada_out=src/gen unittest_import.proto
	protoc --proto_path=src --ada_out=src/gen unittest.proto
	grep -q "type ImportEnum is" src/gen/protobuf_unittest_import.ads
	test -f src/gen/protobuf_unittest_import-importmessage.ads
	test -f src/gen/protobuf_unittest_import-publicimportmessage.ads
	gprbuild -p -P google-protobuf-test.gpr
	bin/pb_harness
	./testcases/build.sh
clean:
	rm -rf .obj bin src/gen


