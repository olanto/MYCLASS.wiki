 public final void next(DoParse a) {
 
 int c = 0;
 
 char r;
 
 try {
 
 
 while (!(Character.isLetter((char) c)) && (c != EOF)) { // skip non letter
 
// if ((char) c == '<') { // skip tag

// while ((c != EOF) && ((char) c != '>')) {

// c = a.in.read();

// a.poschar++;

// }

// }

 c = a.in.read();
 
 a.poschar++;
 
 }
 
 a.cw.setLength(0);
 
 r = (char) c;
 
 while ((Character.isLetter(r)
 
 //|| Character.isDigit(r)
 
 || (char) c == '-') && (c != EOF)) { // get word
 
 a.cw.append(r);
 
 c = a.in.read();
 
 a.poschar++;
 
 r = (char) c;
 
 }
 
 } catch (Exception e) {
 
 e.printStackTrace();
 
 }
 
 a.EOFflag = (c == EOF);
 
 }
 

 /**
 
 * normalised word. lower case trunc if >maxlength get a stem if actived
 
 *
 
 * @param id indexer
 
 * @param w word to be normalised
 
 * @return normalised word
 
 */
 
 @Override
 
 public final String normaliseWord(IdxStructure id, String w) {

 w = w.toLowerCase();
 
 if (w.length() > WORD_MAXLENGTH) {
 
 w = w.substring(0, WORD_MAXLENGTH);
 
 }
 
 if (WORD_USE_STEMMER) {
 
 w = Stemmer.stemmingOfW(w);
 
 }

 return w;
 
 }
 
}