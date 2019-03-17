Welcome to the StockReact wiki!
package com.informatica.wfbuilder.impl;
import java.io.BufferedReader;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.MalformedURLException;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.regex.Pattern;
import java.util.regex.Matcher;
import java.util.stream.Stream;

/**
 * @author akshukla
 */
public class Pat {

    public static void main(String[] args) throws  Exception {
        String text = readLineByLineJava8("/Users/akshukla/Documents/data/mar13.txt");//download(null);
//        writeToFile("/Users/akshukla/Documents/data/mar13.txt",text);
//        String regexp="(\\$)[A-Za-z]+=[0-9]+";//"$TSLA";
        String regexp = "\"symbol\":\"[A-Za-z]+";
        StringBuilder symbols=new StringBuilder();
//        String text = "<abc>esfesf</abc><html><body>$HHWEY=111<div>$TSLA=281.02</div></body></html>";
//        regexp=args[0];
//        text=args[1];
//        String input= new InputStream(args[1]).readAll();
        Pattern pattern = Pattern.compile(regexp);
        Matcher matcher = pattern.matcher(text);
        while (matcher.find()) {
            symbols.append(matcher.group().replaceAll("\"symbol\":\"",""));
            symbols.append(System.lineSeparator());
        }
        writeToFile("/Users/akshukla/Documents/data/March18.symbol",symbols.toString());
    }

    public static String download(String urlLink ) throws Exception{
        URL url;
        InputStream is = null;
        BufferedReader br;
        StringBuilder linebuilder=new StringBuilder();
        String line ="";
        urlLink = (urlLink == null) ?"https://stocktwits.com/discover/earnings-calendar/2019-03-18":urlLink;

        try {
            url = new URL(urlLink);
            is = url.openStream();  // throws an IOException
            br = new BufferedReader(new InputStreamReader(is));

            while ((line = br.readLine()) != null) {
//                System.out.println(line);
                linebuilder.append(line);
            }
        } catch (MalformedURLException mue) {
            mue.printStackTrace();
        } catch (IOException ioe) {
            ioe.printStackTrace();
        } finally {
            try {
                if (is != null) is.close();
            } catch (IOException ioe) {
                // nothing to see here
            }
        }
        return linebuilder.toString();
    }


    public static void writeToFile(String fileName,String content)
        throws IOException {
        FileOutputStream outputStream = new FileOutputStream(fileName);
        byte[] strToBytes = content.getBytes();
        outputStream.write(strToBytes);
        outputStream.close();
    }

    private static String readLineByLineJava8(String filePath)
    {
        StringBuilder contentBuilder = new StringBuilder();
        try (Stream<String> stream = Files.lines( Paths.get(filePath), StandardCharsets.UTF_8))
        {
            stream.forEach(s -> contentBuilder.append(s).append("\n"));
        }
        catch (IOException e)
        {
            e.printStackTrace();
        }
        return contentBuilder.toString();
    }
}
