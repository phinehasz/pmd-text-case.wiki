Welcome to the pmd-text-case wiki!
---
update
```
public class TextParser {
	protected final ParserOptions parserOptions;

	public TextParser(ParserOptions parserOptions) {
		this.parserOptions = parserOptions;
	}

	public TextNode parse(Reader reader) {
		BufferedReader br = new BufferedReader(reader);
		List<String> fileLines = new ArrayList<>();
		try {
			for (;;) {
				String line = null;
				line = br.readLine();
				if (line == null) {
					break;
				}
				fileLines.add(line);
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
		return new TextNode(fileLines);
	}

}
```
TextRuleChainVisitor:  
```
public class TextRuleChainVisitor extends AbstractRuleChainVisitor {


	@Override
	protected void visit(Rule rule, Node node, RuleContext ctx) {

	}

	@Override
	protected void indexNodes(List<Node> nodes, RuleContext ctx) {

	}
}
```
TextRuleViolationFactory:  
```
public final class TextRuleViolationFactory extends AbstractRuleViolationFactory {

    public static final RuleViolationFactory INSTANCE = new TextRuleViolationFactory();

    private TextRuleViolationFactory() {
    }

    @Override
    protected RuleViolation createRuleViolation(Rule rule, RuleContext ruleContext, Node node, String message) {
    	return new ParametricRuleViolation<>(rule, ruleContext, (TextNode) node, message);
    }
    
    protected RuleViolation createRuleViolation(Rule rule, RuleContext ruleContext, Node node, String message, int beginLine, int endLine) {
		ParametricRuleViolation<TextNode> violation = new ParametricRuleViolation<>(rule, ruleContext, (TextNode) node, message);
		violation.setLines(beginLine,endLine);
		return violation;
	}
}
```
```
public class TextHandler extends AbstractLanguageVersionHandler {

	public RuleViolationFactory getRuleViolationFactory() {
		return TextRuleViolationFactory.INSTANCE;
	}

	@Override
	public ParserOptions getDefaultParserOptions() {
		return new ParserOptions();
	}

	public Parser getParser(ParserOptions parserOptions) {
		return new TextParser(parserOptions);
	}

}
```
```
public class TextLanguageModule extends BaseLanguageModule {

    public static final String NAME = "TEXT";
    public static final String TERSE_NAME = "text";

    public TextLanguageModule() {
        super(NAME, null, TERSE_NAME, TextRuleChainVisitor.class, "txt","json","properties","yaml");
        addVersion("1.0", new TextHandler(), true);
    }

}
```
```
public class TextParser extends AbstractParser {

	public TextParser(ParserOptions parserOptions) {
		super(parserOptions);
	}

	@Override
	public TokenManager createTokenManager(Reader source) {
		return null;
	}

	public boolean canParse() {
		return true;
	}

	public Node parse(String fileName, Reader source) throws ParseException {
		return new net.sourceforge.pmd.lang.text.ast.TextParser((ParserOptions) parserOptions).parse(source);
	}

	public Map<Integer, String> getSuppressMap() {
		return new HashMap<>();
	}
}
```
```
public class AbstractTextRule extends AbstractRule implements ImmutableLanguage {

	public AbstractTextRule() {
		super.setLanguage(LanguageRegistry.getLanguage(TextLanguageModule.NAME));
	}

	protected AbstractTextRule(Language language) {
		super.setLanguage(language);
	}

	public void apply(List<? extends Node> nodes, RuleContext ctx) {
		visitAll(nodes, ctx);
	}

	protected void visitAll(List<? extends Node> nodes, RuleContext ctx) {
		 for(Object element : nodes) {
			TextNode node = (TextNode) element;
			List<String> fileStrings = node.fileStrings;
			visit(fileStrings, ctx);
		}
	}

	protected void visit(List<String> fileStrings, RuleContext ctx) {
		int i=1;
		for (String fileString : fileStrings) {
			visitLine(ctx,fileString,i++);
		}
	}

	protected void visitLine(RuleContext ctx,String line,int lineNumber) {}
}
```