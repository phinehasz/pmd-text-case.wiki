```
/**
 * BSD-style license; for more info see http://pmd.sourceforge.net/license.html
 */
package net.sourceforge.pmd.lang.text.ast;

import net.sourceforge.pmd.lang.ast.Node;
import net.sourceforge.pmd.lang.ast.xpath.Attribute;
import net.sourceforge.pmd.lang.ast.xpath.AttributeNode;
import net.sourceforge.pmd.lang.dfa.DataFlowNode;
import org.jaxen.JaxenException;
import org.w3c.dom.Document;

import java.util.Iterator;
import java.util.List;

/**
 * This interface represents all Text.
 */
public class TextNode implements Node, AttributeNode {

	public List<String> fileStrings;

	public TextNode(List<String> fileStrings) {
		this.fileStrings = fileStrings;
	}

	@Override
	public void jjtOpen() {

	}

	@Override
	public void jjtClose() {

	}

	@Override
	public void jjtSetParent(Node parent) {

	}

	@Override
	public Node jjtGetParent() {
		return null;
	}

	@Override
	public void jjtAddChild(Node child, int index) {

	}

	@Override
	public void jjtSetChildIndex(int index) {

	}

	@Override
	public int jjtGetChildIndex() {
		return 0;
	}

	@Override
	public Node jjtGetChild(int index) {
		return null;
	}

	@Override
	public int jjtGetNumChildren() {
		return 0;
	}

	@Override
	public int jjtGetId() {
		return 0;
	}

	@Override
	public String getImage() {
		return null;
	}

	@Override
	public void setImage(String image) {

	}

	@Override
	public boolean hasImageEqualTo(String image) {
		return false;
	}

	@Override
	public int getBeginLine() {
		return 0;
	}

	@Override
	public int getBeginColumn() {
		return 0;
	}

	@Override
	public int getEndLine() {
		return 0;
	}

	@Override
	public int getEndColumn() {
		return 0;
	}

	@Override
	public DataFlowNode getDataFlowNode() {
		return null;
	}

	@Override
	public void setDataFlowNode(DataFlowNode dataFlowNode) {

	}

	@Override
	public boolean isFindBoundary() {
		return false;
	}

	@Override
	public Node getNthParent(int n) {
		return null;
	}

	@Override
	public <T> T getFirstParentOfType(Class<T> parentType) {
		return null;
	}

	@Override
	public <T> List<T> getParentsOfType(Class<T> parentType) {
		return null;
	}

	@Override
	public <T> List<T> findChildrenOfType(Class<T> childType) {
		return null;
	}

	@Override
	public <T> List<T> findDescendantsOfType(Class<T> targetType) {
		return null;
	}

	@Override
	public <T> void findDescendantsOfType(Class<T> targetType, List<T> results, boolean crossFindBoundaries) {

	}

	@Override
	public <T> T getFirstChildOfType(Class<T> childType) {
		return null;
	}

	@Override
	public <T> T getFirstDescendantOfType(Class<T> descendantType) {
		return null;
	}

	@Override
	public <T> boolean hasDescendantOfType(Class<T> type) {
		return false;
	}

	@Override
	public List<? extends Node> findChildNodesWithXPath(String xpathString) throws JaxenException {
		return null;
	}

	@Override
	public boolean hasDescendantMatchingXPath(String xpathString) {
		return false;
	}

	@Override
	public Document getAsDocument() {
		return null;
	}

	@Override
	public Object getUserData() {
		return null;
	}

	@Override
	public void setUserData(Object userData) {

	}

	@Override
	public Iterator<Attribute> getAttributeIterator() {
		return null;
	}
}
```
```
/**
 * BSD-style license; for more info see http://pmd.sourceforge.net/license.html
 */
package net.sourceforge.pmd.lang.text.ast;

import net.sourceforge.pmd.lang.ParserOptions;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.Reader;
import java.util.ArrayList;
import java.util.List;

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
```
/**
 * BSD-style license; for more info see http://pmd.sourceforge.net/license.html
 */
package net.sourceforge.pmd.lang.text.rule;

import net.sourceforge.pmd.RuleContext;
import net.sourceforge.pmd.lang.Language;
import net.sourceforge.pmd.lang.LanguageRegistry;
import net.sourceforge.pmd.lang.ast.Node;
import net.sourceforge.pmd.lang.rule.AbstractRule;
import net.sourceforge.pmd.lang.rule.ImmutableLanguage;
import net.sourceforge.pmd.lang.text.TextLanguageModule;
import net.sourceforge.pmd.lang.text.ast.TextNode;

import java.util.List;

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

	protected void addViolation(Object data,String message, int beginLine){
		addViolationWithMessage(data, null, message, beginLine, beginLine);
	}
}
```
```
/**
 * BSD-style license; for more info see http://pmd.sourceforge.net/license.html
 */
package net.sourceforge.pmd.lang.text.rule;

import net.sourceforge.pmd.Rule;
import net.sourceforge.pmd.RuleContext;
import net.sourceforge.pmd.lang.ast.Node;
import net.sourceforge.pmd.lang.rule.AbstractRuleChainVisitor;

import java.util.List;

public class TextRuleChainVisitor extends AbstractRuleChainVisitor {


	@Override
	protected void visit(Rule rule, Node node, RuleContext ctx) {

	}

	@Override
	protected void indexNodes(List<Node> nodes, RuleContext ctx) {

	}
}
```
```
/**
 * BSD-style license; for more info see http://pmd.sourceforge.net/license.html
 */
package net.sourceforge.pmd.lang.text.rule;

import net.sourceforge.pmd.Rule;
import net.sourceforge.pmd.RuleContext;
import net.sourceforge.pmd.RuleViolation;
import net.sourceforge.pmd.lang.ast.Node;
import net.sourceforge.pmd.lang.rule.AbstractRuleViolationFactory;
import net.sourceforge.pmd.lang.rule.ParametricRuleViolation;
import net.sourceforge.pmd.lang.rule.RuleViolationFactory;
import net.sourceforge.pmd.lang.text.ast.TextNode;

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
/**
 * BSD-style license; for more info see http://pmd.sourceforge.net/license.html
 */
package net.sourceforge.pmd.lang.text;

import net.sourceforge.pmd.lang.AbstractLanguageVersionHandler;
import net.sourceforge.pmd.lang.Parser;
import net.sourceforge.pmd.lang.ParserOptions;
import net.sourceforge.pmd.lang.rule.RuleViolationFactory;
import net.sourceforge.pmd.lang.text.rule.TextRuleViolationFactory;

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
package net.sourceforge.pmd.lang.text;

import net.sourceforge.pmd.lang.BaseLanguageModule;
import net.sourceforge.pmd.lang.text.rule.TextRuleChainVisitor;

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
/**
 * BSD-style license; for more info see http://pmd.sourceforge.net/license.html
 */
package net.sourceforge.pmd.lang.text;

import net.sourceforge.pmd.lang.AbstractParser;
import net.sourceforge.pmd.lang.ParserOptions;
import net.sourceforge.pmd.lang.TokenManager;
import net.sourceforge.pmd.lang.ast.Node;
import net.sourceforge.pmd.lang.ast.ParseException;

import java.io.Reader;
import java.util.HashMap;
import java.util.Map;

/**
 * Adapter for the TextParser.
 */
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
		return new HashMap<>(); // FIXME
	}
}
```