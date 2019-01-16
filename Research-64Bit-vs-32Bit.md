# Disclaimer
Later testing has revealed that single byte-fetches seem to be the fastest anyway, rendering the results of this testing irrelevant

## 32 vs 64-Bit Bytecode on 64-Bit machine
### Hypothesis:
64-Bit bytecode allows for about the same instructions/second as 32-Bit bytecode on a 64-bit machine, due to alignment requiring a 64-Bit fetch anyway.

### Test conducted:
Reading a hex-file filled just with 1-Bits, once interpreted as 64-Bit, once as 32-Bit (the file was copied into memory first)

### Code:
```Cpp
#include <vector>
#include <iostream>
#include <fstream>
#include <chrono>

using ByteCode = uint64_t;
//using ByteCode = uint32_t;

std::vector<ByteCode> readFile()
{
	std::ifstream file("test.hex", std::ios::binary | std::ios::ate);
	auto size = file.tellg();
	file.seekg(0, std::ios::beg);

	auto vectorSize = std::ceil(size / static_cast<float>((sizeof(ByteCode) / sizeof(char))));
	auto contents = std::vector<ByteCode>(vectorSize);
	file.read(reinterpret_cast<char*>(contents.data()), size);
	return contents;
}

int main(void)
{
	auto data = readFile();

	auto before = std::chrono::system_clock::now();
	size_t i = 0;
	for (size_t count = 0; count < 100000; count++)
	{
		for (auto& chunk : data)
		{
			if (chunk > 0)
			{
				i++;
			}
		}
	}
	auto now = std::chrono::system_clock::now();
	auto difference = std::chrono::duration<double>(now - before);
	std::cout << "i: " << i << " Duration: " << difference.count() * 1000.0 << " ms";
}
```

### Testing environment:
* CPU: i7-6700K (default clock speed)
* RAM: 16 GB DDR4
* OS: Windows 10
* Toolchain: Microsoft Visual Studio Community 2017

### Results:
Running the outer loop *"count"* times in both 64-Bit and 32-Bit ByteCode modes yields the following results:

| Bit-depth | File size | count | i | time | instructions/ms |
| --- | --- | --- | --- | --- | --- |
| 32 | 1 KB | 100 000 | 44 000 000 | ~21.9 ms | ~2 009 132 |
| 64 | 1 KB | 100 000 | 22 000 000 | ~11.2 ms | ~1 964 285 |
| 32 | 15.4 MB | 10 000 | 39 424 000 000 | ~20 000 ms | ~1 971 200 |
| 64 | 15.4 MB |  10 000 |  19 712 000 000 | ~11 239 ms | ~1 753 892 |

### Conclusion
As of this preliminary testing, 64-Bit bytecode seems to be only marginally slower than 32-Bit bytecode!
This would allow the use of 64-Bit bytecode in a potential virtual machine without much loss in performance, but with way more freedom in the design of the Instruction set. It would also provide a lot of opportunity for optimization, as more instruction codes could be added for commonly used operations, which might significantly speed up bytecode execution.

**Potential pitfall:**
Having a lot of bytecode instructions may mess with branch prediction in the main loop of the VM...\
This is just a hypothesis though.

**Idea:**
Use all unneeded values of the Opcode part of the bytecode for primitive IDs.
This allows for direct calling of primitives, without switching over the opcode first.

Pseudo-implementation:
```Cpp
void interpret(uint64_t instruction)
{
    char opcode = instruction & 0x000000000000FFFF;
    if(opcode > MAX_OPCODE)
    {
        callPrimitive(opcode)
    }
    else
    {
        switch (opcode)
        {
            ....
        }
    }   
}