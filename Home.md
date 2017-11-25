Welcome to my EWBF BitcoinGold-BotcoinZ Edition wiki!

 - trying research NIST Hash Function Programming competition by Jean-Philippe Aumasson with Equihash Proof-of-Work protocol as a KDF. I played with equihash algorithm for the several last week. The general point is only first global information (each hash for each index to the next layer one at a time) need to be stored in the GPU memory is the fork of collision pairs. Others can be implemented locally for different layers - thanks to Tromp and NIST for the idea.

NIST noted main factor that figured into its selection as it announced the finalists hash_function_competition:

 - Performance: "A couple of algorithms were wounded or eliminated by very large hardware gate area requirement – it seemed that the area they required precluded their use in too much of the potential application space." 

  So equihash release memoryless computation: run recursive memoryless collision search for expanding functions: 2 to degree of n/2 + 2k + n/(k+1). On GPU this leads to increased memory bandwidth

