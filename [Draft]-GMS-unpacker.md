# GMS Unpacker

_A tool to unpack any GMS to the uncompressed RAW file._

## Source Code

```
#include <cstdint>
#include <cstring>
#include <cstdlib>
#include <cassert>
#include <cstdio>
#include <Windows.h>

extern "C" {
#include "zlib.h"
}

#define GLACIER_GMS_ZLIB_WBTS -15

struct GMS
{
	int field_0;
	int m_raw;
	int field_8;
	int field_C;
	int field_10;
	int field_14;
};

struct GMSFileEntry
{
	int field_0;
	int field_4;
	int field_8;
};

bool GMS_Decompress(GMS* gms, unsigned char* gmsDecompressed, int gmsInLength)
{
	if (gms->field_14 == 1)
	{
		const int length = (gms->field_C >= gmsInLength) ? gms->field_C : gmsInLength;
		memcpy(gmsDecompressed, (void*)(gms->m_raw + 9), length);
		return true;
	}

	GMSFileEntry* entry = (GMSFileEntry*)gms->m_raw;

	z_stream stream;
	stream.avail_in = gms->field_8;
	stream.next_in = (unsigned char*)&entry->field_8 + 1;
	stream.next_out = gmsDecompressed;
	stream.avail_out = gmsInLength;
	stream.zalloc = Z_NULL;
	stream.zfree = Z_NULL;

	if (inflateInit2(&stream, -15) != Z_OK)
	{
		printf("inflateInit2() failed!\n");
		return false;
	}

	int result = inflate(&stream, Z_FINISH);
	inflateEnd(&stream);

	if (result != Z_STREAM_END || result != Z_BUF_ERROR && !stream.avail_out)
	{
		printf("inflate() failed with error code %d\n", result);
		return false;
	}

	return true;
}


int main(int argc, char** argv)
{
	if (argc < 3)
	{
		printf("ERROR: You need to specify input and output files!\n\tUsage: gmstool.exe [GMS File] [Path to new uncompressed GMS]\n");
		return 0;
	}

	const char* inFile  = argv[1];
	const char* outFile = argv[2];

	printf(" *** GMS TOOL ***\n");
	printf(" * IN  : %s\n", inFile);
	printf(" * OUT : %s\n", outFile);

	FILE* fp = fopen(inFile, "rb");
	if (!fp)
	{
		printf("Failed to open file %s\n", inFile);
		return -400;
	}

	fseek(fp, 0L, SEEK_END);
	auto rawBufferSize = ftell(fp);
	rewind(fp);

	char* rawBuffer = (char*)malloc(rawBufferSize);
	auto readyBytes = fread(rawBuffer, sizeof(char), rawBufferSize, fp);

	if (rawBufferSize != readyBytes)
	{
		printf("Failed to read full contents from raw stream! Required %d ready %d\n", rawBufferSize, readyBytes);
		fclose(fp);
		return -1;
	}
	fclose(fp);

	// decompress
	GMS gms = { 0 };
	gms.field_0 = 1;
	gms.m_raw = (int)rawBuffer;

	int v5 = *(unsigned long*)rawBuffer;

	gms.field_C = v5;
	gms.field_8 = *(unsigned long*)(rawBuffer + 4);
	gms.field_14 = (*(unsigned char*)(rawBuffer + 8)) != 0;

	int outBuffSize = (v5 + 15) & 0xFFFFFFF0;
	unsigned char* outBuffer = (unsigned char*)malloc(outBuffSize);
	memset(outBuffer, 0x0, outBuffSize);
	GMS_Decompress(&gms, outBuffer, outBuffSize);

	printf(" *** DUMP ***\n");
	printf(" Decompressed size: 0x%.8X (%d)\n", gms.field_C, gms.field_C);
	for (int i = 0; i < outBuffSize; i += 4)
	{
		printf("%.4X %.2X %.2X %.2X %.2X\n", i, outBuffer[i], outBuffer[i + 1], outBuffer[i + 2], outBuffer[i + 3]);
	}

	FILE* outFP = fopen(outFile, "a+");
	if (outFP)
	{
		fwrite(outBuffer, sizeof(char), outBuffSize, outFP);
		fclose(outFP);
	}
	else
	{
		printf("Failed to open file %s to write result!\n", outFile);
	}

	printf(" --- DONE ---\n");

	free(rawBuffer);
	free(outBuffer);

	return 0;
}
```

## Binaries & Build details

**Required** : precompiled zlib as DLL.

**Prebuild** : [Dropbox](https://www.dropbox.com/s/b7pwwn4pgfhg5an/gmstool_release_v0.0.1.zip?dl=0)